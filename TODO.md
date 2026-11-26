# TODO (AI-generated)

Work that was identified while working with an AI coding assistant but not done, and that no plan currently covers. Add to this file rather than
leaving the note in a source comment or in documentation aimed at operators.

Entries are grouped by the branch or task they came out of, so that they can be judged in the context that produced them. Add a new section when
working on a branch that has none yet, and drop a section once its items are done or no longer apply.

## `gitlab19-auth-compatibility` — GitLab 19 compatibility and the OAuth sign-in flow

### Terminate the session when an OAuth token refresh fails permanently

`GitLabOauthTokenProvider` backs off after a failed refresh, but it can't recover from one: GitLab invalidates the old refresh token as soon as it issues a
new pair, so a response we never receive leaves the session holding a refresh token that will never work again. Every subsequent API call and Git operation
then fails with a 401 that the user can only escape by signing out and back in, with nothing telling them to.

The session should instead be invalidated and the user prompted to sign in again. That needs a way to distinguish a permanent failure (GitLab answers
`invalid_grant`) from a transient one, and a path from the provider — which is called from background threads as well as the UI thread — to something that
can end the Vaadin session.

### Scale the OAuth token refresh leeway to the token's lifetime

`GitLabOauthTokenProvider` refreshes when the access token is within a fixed `REFRESH_LEEWAY_SECONDS` (60) of expiring. If an instance is ever configured
with an OAuth token lifetime at or below that, the condition is true from the moment the token is issued, so every gitlab4j request and every JGit
credentials lookup mints a new token. Successful refreshes don't arm the failure back-off, so nothing damps it.

No realistic instance runs a lifetime that short — GitLab's default is 2 hours — so this is about degrading sensibly rather than a bug we've hit. Deriving
the leeway from the lifetime, e.g. `min(60, expiresIn / 2)`, would be enough.

NB: Doorkeeper carries `expires_in` over to the token it mints on refresh instead of re-reading the configured default, so a lifetime that was low when a
session started stays low for that session no matter what the setting is changed to afterwards.

### Report why a synchronization couldn't complete its merge

`GitProjectHandler.synchronizeWithRemote` returns `false` from two places that mean different things to the user: the merge request can't be merged because
of conflicts they have to resolve in GitLab, and the merge request didn't end up merged although it could have been, which includes GitLab-side states like
`checking` that are worth simply retrying. `GraphWorktreeProject` passes the boolean through to `openProjectListener.ready(null)`, so both produce the same
notification, which hedges across the two.

Carrying a small result type instead of the boolean — merged, needs manual resolution, not completed — would let the notification say which of the two
happened and what to do about it. Genuine failures already take a separate route via the `ExecutionListener`'s error method.

### Stop logging the same background failure twice, and always log who it happened to

Any failure in a `BackgroundService` callable is logged twice: once by `UIBackgroundService` (a bare `"Error"` plus the stack trace) and again by
`CatmaApplication.showAndLogError`, when the `ExecutionListener` reports it. That applies to 7 of the 19 `error` implementations, across roughly 15 `submit`
call sites in analysis, annotation, the project view and the document wizard.

Neither of the two is redundant as things stand. `showAndLogError` is the only one carrying the username and the message the user was shown, and the
`UIBackgroundService` entry is the only record when the UI has detached, because `listener.error` is skipped in that case.

Two things would also make the log easier to follow:

- `UIBackgroundService` logs a bare `"Error"`, so there is nothing tying it to the entry that `showAndLogError` writes for the same incident. Including the
  callable's class would be enough.
- The username should be logged wherever it can be determined, not only by `showAndLogError`. Operators otherwise can't tell which user an entry belongs to
  on an instance with several people working at once.

Worth knowing when changing any of this: `ErrorDialog` renders the message passed to `showAndLogError` followed by `exception.getMessage()` - the outermost
message only. Whatever an exception is wrapped in on its way up is therefore the only exception text the user ever sees, and a null message renders as
nothing at all.

### Attach the project context to synchronization failures without a third log entry

`GraphWorktreeProject$19.call` logs the project name, ID and user before rethrowing, purely to record which project a failed synchronization belongs to.
That makes three entries for one incident rather than the two described above.

Wrapping the exception with that context instead is the obvious replacement and is the wrong one here: the context is of no use to a user who knows which
project they are in, and by the note above it would displace `"GitLab's token endpoint did not return an access token..."`, or whatever else went wrong,
from the dialog - which is the part they are asked to include in a bug report.

### Extend the startup capabilities checks to other properties

`GitLabCapabilitiesCheckServlet` currently checks the GitLab admin token and OAuth application.

Other properties could be validated the same way — that `SQLITE_DB_BASE_PATH` holds a database, that `GIT_REPOSITORY_BASE_PATH` and
`API_GIT_REPOSITORY_BASE_PATH` are writable and distinct, that `MAIL_*` will actually send once `DEV_MAIL_LOG_ONLY` is off — so it is worth deciding what
should be checked under the "definite misconfiguration is fatal, can't tell is not" principle.

### Surface OAuth error responses in the web app

`CatmaApplication.handleRequestOauth` guards on `code != null`, but an OAuth error response carries no code, so an error redirect from GitLab falls
straight through the guard: `handleRequestToken` runs instead and the user lands back on the not-logged-in entry page with nothing shown and nothing
logged. That covers everything GitLab can return - `access_denied`, `invalid_scope`, `server_error`, `temporarily_unavailable` - so from the user's side
signing in simply appears to do nothing.

`GitLabOauthHandler.handleCallbackAndGetTokens` already rejects an error response with `OauthException("External error: ...")`, which
`CatmaApplication` would route through `showAndLogError`, but it is only ever called when there is a code, so that path is dead for the case it was
written for. Widening the guard to `code != null || error != null` is enough to reach it.

The REST API handles the same thing separately and differently: `AuthService.gitLabOauthCallback` singles out `access_denied` and answers 200 with a
plain-text URL to restart from, leaving every other error to become a 500. Worth knowing when changing it that this defends a path our own configuration
closes - the OAuth application is registered as trusted, so there is no consent screen and hence no Deny button, and the comment there ("the user
cancelled the auth process with GitLab") describes something that can only happen where an operator registered the application by hand without ticking
Trusted. What an error response means belongs in the handler that both callers share, which would let the API's special case move there or go.

### Don't discard invitation parameters when account creation is abandoned

`CreateUserDialog.close()` calls `Page.replaceState(BASE_URL)` unconditionally, which is right after an account signup token has been consumed. When the
dialog was opened from a group or project invitation, however, `RequestTokenHandler` deliberately keeps that token alive so the invitation can still be
accepted, and cancelling or failing out of the dialog now strips `?action=…&token=…` from the URL. The token remains valid in the cache, but the user has no
way back to it short of the original invitation email.

`close()` should only reset the URL for the `verify` action, mirroring what the success path already does when it decides whether to carry the parameters
through the OAuth flow.

## `security-hardening` — fixes for a stored XSS report and related issues

### Filter KWIC rows by their text, not their markup

`KwicQueryResultRowItem` and `KwicPropertiesAsColumnsQueryResultRowItem` return their rendered HTML from `getFilterKey()`. That HTML is never a single
character long, so the punctuation filter never removes a KWIC row. Returning the keyword text would fix it, if annotated punctuation should be
filtered there at all.

### Shorten annotation property values before escaping them

`AnnotationDetailsPanel` escapes a property value (`HtmlEscaper.escape(value)`) and only then does `AnnotationPropertyValueDataItem` shorten it. The cut can
fall in the middle of an entity, and the escaped value is also what gets sorted. The item should keep the raw value and escape it after shortening.
This is a display problem, not a security one.

### Close the URL import's connection on failure and report the HTTP status

`UploadStep.fetchFileURL` opens the connection on the UI thread (`PublicUrlOpener.open`), but nothing disconnects it if a later step fails before
the background download starts, e.g. creating the temp folder. A 4xx or 5xx response is also passed on as a normal connection, so the download then
fails with a bare `FileNotFoundException`/`IOException` naming the URL rather than the status. Checking the response code in `open` (or before
downloading) and disconnecting on failure would fix both.

### Show the alphabetically first tags in a collapsed tagset's summary

Both `TagsetDataItem`s (`module/tags` and `module/annotate/annotationpanel`) apply `.limit(3)` before `.sorted(...)`, so the summary shows the first
three root tags in insertion order, sorted among themselves, rather than the first three alphabetically. A tagset with root tags Z, Y, X, A shows
"X, Y, Z..." instead of "A, X, Y...". Sorting before limiting fixes it.

## GitLab database diagnostics — warnings shown by GitLab's database diagnostics page

### Cover autovacuum tuning in the Docker README's multi-user steps

Omnibus runs autovacuum with `autovacuum_vacuum_cost_delay` at 20ms and `autovacuum_vacuum_cost_limit` at PostgreSQL's 200, so it vacuums at roughly a
tenth of stock PostgreSQL's speed, and the limit is shared between all running workers. That's fine for a single-user Standalone instance, but on a busy
multi-user one autovacuum can fall behind. The "Multi-User" section of `docker/README.md` should gain a step adding
`postgresql['autovacuum_vacuum_cost_limit'] = "2000"` to `gitlab.rb`, with a `CHANGELOG.md` entry under "Docker (Standalone)" pointing deployments that
have already gone through those steps at it. Single-user defaults should stay as they are, as `bootstrap.sh` deliberately follows GitLab's
memory-constrained recommendations.

`autovacuum_work_mem` could be mentioned in the same step as optional for larger instances. Unset, it inherits `maintenance_work_mem` (16 MB under
Omnibus), which is fine at the 6 GB minimum but small for large tables. Omnibus has no `gitlab.rb` setting for it, so it can only be set with
`ALTER SYSTEM`, and any advice should be sized to the RAM given to Docker rather than be a fixed number.

### Warn at startup when the database's collation versions don't match glibc

The PostgreSQL data lives in the `$GITLAB_HOME` volume, but glibc comes from GitLab's base image. When GitLab moves that image to a newer Ubuntu
release, an existing Standalone install picks up a new glibc just by pulling our next image, and text indexes built under the old sort rules can go
silently corrupt (see GitLab's `doc/administration/postgresql/upgrading_os.md`).

`bootstrap.sh` should compare `collversion` with `pg_collation_actual_version(oid)` via `gitlab-psql` once GitLab is up, and print a warning pointing at
the changelog on a mismatch, like it already does for the changelog notice. It should only warn, not reindex: a reindex can take a long time and fails on
any duplicate keys that got past a corrupt unique index, so it needs a person. Skip the `default` collation, whose `collversion` is always empty; the
database-level version is `pg_database.datcollversion`, compared against `pg_database_collation_actual_version(oid)`.

### Check for a glibc change when bumping the base image

Whenever the `FROM` line in `docker/Dockerfile` changes, compare `ldd --version` between the old and new `gitlab/gitlab-ee` tags (e.g.
`docker run --rm --entrypoint ldd <image> --version`). If glibc changed, add a `CHANGELOG.md` entry under "Docker (Standalone)" with the steps: rebuild
the indexes (`REINDEX DATABASE gitlabhq_production`, or `CONCURRENTLY` while running), then `ALTER DATABASE gitlabhq_production REFRESH COLLATION VERSION`
and `ALTER COLLATION "<name>" REFRESH VERSION` for each mismatched collation, since the former doesn't cover the latter. Where to record this as a step
of the image's release process is still open: a release checklist, if there is one, or a comment beside the `FROM` line.

# Changelog

Notable changes to CATMA, and the steps needed to update an existing installation. Each version has separate sections for
[self-hosted](doc/SELF-HOSTING.md) installations and for [CATMA Standalone](docker/README.md) (the Docker image). Read the section for your scenario before
updating, and apply the steps for every version between the one you are running and the one you are updating to.

## 7.4.1

### General

- CATMA now requires Java 25 or later, with Jetty 12.0.22 or later.

## 7.4.0

### General

- Users now sign in on the GitLab backend's own login page, from which they are redirected back to CATMA. CATMA no longer handles passwords itself.
- Sign-in with Google is now provided by GitLab, as a button on that same login page. Accounts are still created through CATMA, and accounts created by
  CATMA's former Google sign-in need no migration – they are linked by email address the first time their owner signs in with Google.
- GitLab 19 is now supported. GitLab 19.0 removed the "external" password-based sign-in that earlier CATMA versions relied on, which is what made the changes
  above necessary.
- Importing a document from a URL now only works for `http` and `https` URLs whose host has a public address. Hosts on a local or private network have to
  be allowed explicitly, see the steps for your scenario below.

**Breaking REST API changes:**
- `/api/v1/auth` no longer accepts a username and password (HTTP Basic authentication). Pass a GitLab access token instead (bearer authentication or the
  `access_token` form parameter), or use the browser-based flow below.
- The browser-based authentication endpoint has moved from `/api/v1/auth/google` to `/api/v1/auth/gitlab`, and now signs users in through GitLab.

We are not releasing a new API version for these changes: they are a consequence of GitLab's removal of the "external" password-based sign-in, so the old
behaviour can't be offered anymore.

### Self-Hosting

Update GitLab together with CATMA – older GitLab versions have known security vulnerabilities. Follow GitLab's
[upgrade path](https://gitlab-com.gitlab.io/support/toolbox/upgrade-path/), which may include required intermediate versions, and wait for all
[background migrations](https://docs.gitlab.com/update/background_migrations/#check-for-pending-database-background-migrations) to finish before each
subsequent step.

Then, before deploying the new CATMA version:

1. **Register the OAuth application** that users sign in through, as described under
   [Create the OAuth Application](doc/SELF-HOSTING.md#create-the-oauth-application), and add its credentials to your `catma.properties` file as two new
   properties: `GITLAB_OAUTH_CLIENT_ID` and `GITLAB_OAUTH_CLIENT_SECRET`. CATMA checks the application at startup and refuses to start if it is missing or
   misconfigured, naming the problem in the servlet container log.
2. **Replace the admin token** if it doesn't have the `sudo` scope, which is now required in addition to `api`. Scopes can't be added to an existing token, so
   create a new one as described under
   [Create a Personal Access Token for the Admin Account](doc/SELF-HOSTING.md#create-a-personal-access-token-for-the-admin-account) and update the
   `GITLAB_ADMIN_PERSONAL_ACCESS_TOKEN` property. CATMA checks the token at startup and refuses to start if a scope is missing, naming it in the servlet
   container log.
3. **If you offer Google sign-in**, move it to GitLab as described under [Google Sign-In (Optional)](doc/SELF-HOSTING.md#google-sign-in-optional). In
   particular, `gitlab_rails['omniauth_enabled'] = true` is new, and `omniauth_allow_single_sign_on`, `omniauth_sync_profile_from_provider` and
   `omniauth_sync_profile_attributes` should be removed from `gitlab.rb` if you had set them – the section explains why.
4. **If your users import documents by URL from internal hosts**, e.g. an institutional repository on your intranet, list those hosts in the new
   `DOCUMENT_URL_IMPORT_ALLOWED_INTERNAL_HOSTS` property (see the [template](src/main/resources/catma.properties)).
5. **Remove obsolete properties** from your `catma.properties` file: `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_SECRET` and `RESET_PASSWORD_URL`.
6. **Update Jetty to 12.0.22 or later** if you run it on Java 25 or later. Otherwise CATMA fails to start with "Unable to parse class" errors – see
   [Java Web Server and Servlet Container](doc/SELF-HOSTING.md#java-web-server-and-servlet-container).
7. **Make sure port 5701 on `127.0.0.1` is free** on the CATMA host. CATMA's embedded Hazelcast now listens only there and no longer moves to another
   port, so CATMA fails to start if something else is using it.

We also recommend that you update GitLab's appearance settings (*Admin → Settings → Appearance*), because users now see GitLab's login page every time they
sign in to CATMA, and its description should tell them where they are and why. You can use the
[GitLab configuration Ruby script](docker/scripts/gitlab_config.rb#L129-L159) as a reference: besides the description, it sets the site name and logos, and
links to CATMA's terms of use and privacy policy from GitLab's terms of service (*Admin → Settings → General → Terms of Service and Privacy Policy*).

Finally, we recommend that you disable GitLab's activity notifications for existing users. CATMA does this for every account it creates through sign-up, but
accounts that CATMA's former Google sign-in created automatically were missed, so their owners may be receiving GitLab emails for activity in CATMA (such as
comments, which are stored as GitLab issues and notes). The [migration script](doc/migration_scripts/disable_user_notifications.rb) sets the global
notification level to "disabled" for every user except admins and GitLab's bot and internal accounts. Note that this also overrides the choice of users who
have deliberately set a different level. GitLab's security and membership emails (e.g. unknown sign-in, password changed, added to a project) are sent
regardless. Copy the script to the GitLab server and run it there, first as a dry run, which reports the current levels and what would change, without
changing anything:

```
sudo DRY_RUN=1 gitlab-rails runner /path/to/disable_user_notifications.rb
sudo gitlab-rails runner /path/to/disable_user_notifications.rb
```

### Docker (Standalone)

The image is now based on GitLab 19.4.11 (`7.4.0-gl19.4.11`). It now uses OpenJDK instead of Oracle's JDK, and an updated version of Jetty.

Follow the usual [update process](docker/README.md#update-process). GitLab requires an intermediate step: update to `7.4.0-gl19.2.7` first, wait for all
background migrations to finish, and only then update to `7.4.0-gl19.4.11`.

Once you are running `7.4.0-gl19.4.11`, complete the following steps. In the paths below, `/etc/gitlab/` corresponds to `$GITLAB_HOME/config/` on the host and
`/data/catma/` to `$CATMA_HOME/data/` if you use bind mounts as described under [Server Deployment](docker/README.md#server-deployment). Otherwise, edit the
files within the container (e.g. after running `docker exec -it catma-standalone /bin/bash`).

1. **Register the OAuth application** that users sign in through. Sign in to GitLab as `root` and follow the steps under
   [Create the OAuth Application](doc/SELF-HOSTING.md#create-the-oauth-application). The redirect URIs are based on your `CATMA_URL` – for the default
   `http://catma.localhost:8089`:
   ```
   http://catma.localhost:8089/
   http://catma.localhost:8089/api/v1/auth/gitlab/callback
   ```
   Then add the credentials to `/data/catma/catma.properties` as two new lines (your existing file predates these properties, so they won't be there yet):
   ```
   GITLAB_OAUTH_CLIENT_ID=<application-id>
   GITLAB_OAUTH_CLIENT_SECRET=<secret>
   ```
   CATMA checks the application when it starts (step 5) and refuses to start if it is missing or misconfigured, naming the problem in the Jetty log
   (`/opt/jetty_web/catma_base/logs/` in the container, `$CATMA_HOME/logs/` on the host with bind mounts).
2. **Fix the `external_url` setting** in `/etc/gitlab/gitlab.rb`. Earlier versions of the image wrote it as an assignment, which GitLab ignores. Replace the
   line `external_url = '<your-gitlab-url>'` with `external_url '<your-gitlab-url>'` (no equals sign). Then replace the line `nginx['listen_port'] = ...`
   just below it with the following, which is what the image now writes for new containers:
   ```
   gitlab_rails['nginx']['listen_port'] = <your-gitlab-port>
   gitlab_rails['nginx']['listen_https'] = false
   ```
   Now that `external_url` takes effect, GitLab would otherwise take the port and protocol to listen on from it – with an `https://` URL, it would try to
   terminate SSL itself. (GitLab has used the `gitlab_rails['nginx'][...]` keys since version 19.2; the top-level `nginx[...]` keys still work, but are
   deprecated.)
3. **If you offer Google sign-in**, update the OmniAuth settings in `/etc/gitlab/gitlab.rb` as shown under [Multi-User](docker/README.md#multi-user): add
   `gitlab_rails['omniauth_enabled'] = true`, and remove the `omniauth_allow_single_sign_on`, `omniauth_sync_profile_from_provider` and
   `omniauth_sync_profile_attributes` lines. Then remove `GOOGLE_OAUTH_CLIENT_ID` and `GOOGLE_OAUTH_CLIENT_SECRET` from `/data/catma/catma.properties`.
4. **If your users import documents by URL from hosts on your local network**, list those hosts in the new `DOCUMENT_URL_IMPORT_ALLOWED_INTERNAL_HOSTS`
   property in `/data/catma/catma.properties` (see the [template](src/main/resources/catma.properties)).
5. **Restart the container** (e.g. `docker restart catma-standalone`) so that both GitLab and CATMA pick up the changes.

Optionally, you can remove the obsolete `RESET_PASSWORD_URL` line from `/data/catma/catma.properties`. The admin token needs no changes, as the image has
always created it with the required scopes.

We also recommend updating GitLab's appearance settings, as described at the end of the [Self-Hosting](#self-hosting) section above. The logos that the
configuration script refers to can be found in [docker/assets](docker/assets).

Finally, we recommend disabling GitLab's activity notifications for existing users, as described at the end of the [Self-Hosting](#self-hosting) section
above. The script isn't part of the image, so copy it into the container and run it there:

```
docker cp doc/migration_scripts/disable_user_notifications.rb catma-standalone:/tmp/
docker exec -it -e DRY_RUN=1 catma-standalone gitlab-rails runner /tmp/disable_user_notifications.rb
docker exec -it catma-standalone gitlab-rails runner /tmp/disable_user_notifications.rb
docker exec catma-standalone rm /tmp/disable_user_notifications.rb
```

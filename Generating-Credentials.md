## GitHub

For GitHub, your config username is your account's username and for token you need to go to this page: https://github.com/settings/tokens/new and create a new Personal access token (Classic) with read repository permissions.

<img width="1259" alt="image" src="https://github.com/user-attachments/assets/1d7f60d4-2ad7-40bd-a1ff-2531b6363454">


## GitLab

For GitLab, your config username is your account's username and for token you need to go to this page: https://gitlab.com/-/user_settings/personal_access_tokens and generate a new access token with at least read permissions.

<img width="1159" alt="image" src="https://github.com/user-attachments/assets/7103131d-648a-4948-aeec-d0480289cfae">


## Bitbucket

Bitbucket no longer accepts app passwords. Use an Atlassian API token instead (needs a git-sync release newer than v0.21.0):

1. Open https://id.atlassian.com/manage-profile/security/api-tokens and choose **Create API token with scopes**.
2. Select **Bitbucket** as the app and give the token the `read:repository:bitbucket` scope, which covers listing and cloning your repositories. See [Atlassian's guide](https://support.atlassian.com/bitbucket-cloud/docs/using-api-tokens/) for the full list of scopes.
3. Put the token in `tokens` and set `email` to the email address of your Atlassian account. `username` is not needed.

```yaml
platform: bitbucket
email: you@example.com
tokens: [your-api-token]
workspace: your-bitbucket-workspace
```

API tokens expire after at most one year. When a token expires the sync fails and, if you have notifications set up, you are notified, so create a new token and update `tokens`.

> **NOTE:** Atlassian removed Bitbucket wikis and the Bitbucket issue tracker on 20 August 2026, so `include_wiki` and `include_issues` have nothing to back up on Bitbucket. Wikis that git-sync backed up before that date stay in your backup directory.

## Gitea

For Gitea, your config userame is your account's username and for token you need to go to this page: https://gitea.com/user/settings/applications (replace `gitea.com` with your self hosted URL if you are self-hosting it already) and generate a new access token with at least read permissions for user and repository.

<img width="1017" alt="image" src="https://github.com/user-attachments/assets/730ec591-357e-4247-9f35-73da224561c0" />

## Forgejo

For Forgejo, your config userame is your account's username and for token you need to go to this page: https://codeberg.org/user/settings/applications and generate a new access token with at least read permissions for user and repository.

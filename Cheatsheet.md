Add a new model. Create new result classes. Note that while this command is quite helpful when adding new tables, it adds a lot of comments and remove some of existing functionality. Use with caution, don't commit blindly.

    carton run script/prc_create.pl model PRCDB DBIC::Schema PRC::Schema create=static components=TimeStamp dbi:SQLite:prc.db on_connect_do="PRAGMA foreign_keys = ON"

Uninstall nginx and cleanup.

    apt purge -y nginx nginx-common && apt autoremove -y

Restart nginx.

    systemctl reload nginx

Check for nginx config syntax.

    sudo nginx -t

Add this to nginx config to serve static files off of nginx.

    location /static {
      root /root/PRC/root;
    }

Install exactly the CPAN module versions that was installed on dev (via cpanfile.snaphot).

    carton install --deployment

Get Standalone HTTPS Certificate.

    apt install certbot
    certbot certonly --agree-tos -m=email@address.com --non-interactive \
      --standalone --preferred-challenges http -d pullrequest.club

Run with starman, with SSL.

    CLIENT_ID=xxxx CLIENT_SECRET=yyyy \
      perl -Ilocal/lib/perl5 -Ilib local/bin/starman --enable-ssl \
      --ssl-key-file=/etc/letsencrypt/live/pullrequest.club/privkey.pem \
      --ssl-cert-file=/etc/letsencrypt/live/pullrequest.club/fullchain.pem \
      prc.psgi

Manually getting people that will get an assignment.

    select user_id, github_login, is_deactivated, tos_agree_time
    from user u
    where assignment_level = 10
    and is_deactivated =0
    and not exists (
      select * from assignment a
      where u.user_id = a.user_id
      and a.status = 0
    );

Manually getting repos that expects an assignee.

    .width 5 50 10 5 5
    select repo_id, github_full_name,
    github_language as lang,
    github_open_issues_count as issue,
    github_stargazers_count as star from repo
    where accepting_assignees = 1 and gone_missing = 0
    and user_id in (
      select user_id from user where assignee_level = 10
      and is_deactivated = 0
    )
    order by issue,star;

Same as above, limited to repos that never had a completed assignment.

    .width 5 50 10 5 5
    select repo_id, github_full_name,
    github_language as lang,
    github_open_issues_count as issue,
    github_stargazers_count as star from repo
    where accepting_assignees = 1 and gone_missing = 0
    and not exists (
      select * from assignment where
      assignment.repo_id = repo.repo_id
      and assignment.status = 10
    )
    and user_id in (
      select user_id from user where assignee_level = 10
      and is_deactivated = 0
    )
    order by issue,star;

Get a list of all assignments

    select strftime('%m', month) as month,
    user.github_login, user.user_id,
    repo.repo_id, repo.github_full_name, status
    from assignment
    join repo on repo.repo_id = assignment.repo_id
    join user on user.user_id = assignment.user_id;

Authors & count of assignments of their repos

    select github_login, count(*) from assignment
    join repo on repo.repo_id = assignment.repo_id
    join user on repo.user_id = user.user_id
    group by 1 order by 2;
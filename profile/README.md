# TaskRite

**Plan work, support customers and talk to your team in one place, on your own server.**

![Task board with a running sprint](https://raw.githubusercontent.com/taskrite/taskrite-web/main/docs/screenshots/board.png)

- **Work:** task boards, backlog, sprints, calendar and time tracking
- **Customers:** support tickets and a customer portal
- **Team:** group chat and notifications
- **Development:** GitLab repositories, merge requests and pipelines next to your tasks

The interface is available in English and Turkish.

## Try it

You need Git and Docker with Compose:

```bash
git clone https://github.com/taskrite/taskrite-api.git
git clone https://github.com/taskrite/taskrite-web.git
cd taskrite-api
docker compose up -d
```

Then open <http://localhost:3000>. The [quick start](https://github.com/taskrite/taskrite-api#quick-start-with-docker) explains the first sign-in and how to use PostgreSQL instead of SQL Server.

## Repositories

| Repository | Contents |
| --- | --- |
| [**taskrite-api**](https://github.com/taskrite/taskrite-api) | Backend on .NET 10 with SQL Server or PostgreSQL, and the installation guide. **Start here.** |
| [**taskrite-web**](https://github.com/taskrite/taskrite-web) | Browser client built with React and TypeScript |

## Open core

The core of TaskRite, the Community edition, is free and open source under AGPL-3.0. TaskRite Enterprise adds further modules, installation and support under a commercial license. The [website](https://taskrite.com.tr/en/#solutions) compares both editions.

Bug reports, ideas and pull requests are welcome in the repository they belong to.

---

**TR** · TaskRite'ın çekirdeği açık kaynaktır; kendi sunucunuza ücretsiz kurabilirsiniz. Ayrıntılar için: [taskrite.com.tr](https://taskrite.com.tr)

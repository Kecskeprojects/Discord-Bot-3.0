# Improvement notes

Open work, kept so it can be picked up later. This file covers every project in the repository. Items are removed once they are applied; the git history has the earlier work. Known issues left as they are are in `known-issues.md`, and decisions and code facts in `decisions.md`. Last brought up to date 2026-12-08.

## 1. Discord.Net: optional modernization (investigated 2026-11-15)

When checked, Discord.Net 3.20.2 was the latest release, no `[Obsolete]` Discord.Net APIs were in use, and Discord.Commands was not deprecated. The docs note that text commands need the privileged MessageContent intent and recommend slash commands.

- **Slash commands.** MessageContent only needs Discord approval once the bot is in 100+ servers, so text commands are fine for a self-hosted bot. Slash commands would bring built-in argument parsing, autocomplete and permissions, but would be a large migration.
- **Components V2** (stable since 3.18) could replace the embed + button layouts for help paging, bias lists and poll editing. Cosmetic, not required.
- **Modal improvements** (3.19–3.20): select menus, checkboxes and radio groups in modals could simplify the weekly poll and idol edit modals.

## 2. Cleaning up the external services (not investigated yet)

The `Services/` folder (API wrappers, scrapers and CLI tools, most of them behind `Interfaces/Services/`) has grown over time. Investigate whether these services can be cleaned up or split, and whether one or more base classes would help, e.g. a shared base for REST API clients and one for the Puppeteer scrapers. The tests replace many of them through their interfaces, so a cleanup should keep those. These services stay in the bot, unlike the database layer in `DatabaseORM`.

## 3. Last.fm: past periods and daily listens (not started)

- **Past periods in all list commands.** Let users ask for a specific past year, and possibly a half year, quarter, month or week. Today only the rolling periods Last.fm supports work (`7day`, `1month`, `3month`, `6month`, `12month`, `overall`; see `LastFmHelper.LastfmTimePeriod`). The `user.getWeekly*Chart` endpoints return older data for a time range given as Unix timestamps:
  - `?method=user.getweeklychartlist&user=[username]&api_key=[API_KEY]&format=json` lists the available ranges.
  - `?method=user.getweeklyartistchart&user=[username]&api_key=[API_KEY]&from=1704067200&to=1735689599&format=json` returns one range (this example is the whole of 2024).
- **Daily listens.** Last.fm has no `day` period. Add a method in `LastFmApi` (`BaseRequests`) that builds daily stats from the recent tracks endpoint when the requested period is `day` (or anything that converts to it), and use it from the list commands.

## 4. Instagram and Twitter embeds (investigated 2026-11-17)

Can the disabled embeds be turned back on as they are, with adjustments and without logging in?

**How they work today:**
- **Instagram (`InstaScraper`):** a plain `HttpClient` GET (no User-Agent) to `instagram.com/graphql/query/?doc_id=8845758582119845&variables={"shortcode":…}`.
  - The call in `CommandHandler` is commented out, and so is the Instaloader path in `InstagramEmbedFeature`.
  - `instaloader.exe` is still in `External Files/Dependencies/Instagram`.
- **Twitter (`TwitterScraper`):** headless Chrome opens the tweet page logged out and reads the page's own `TweetResultByRestId` GraphQL response. Only the commented-out `!twt` command calls it.
  - The Chrome build doesn't matter any more (`decisions.md`, the Chrome 117 comment).

**Test (one request, logged out, a well-known public post):**
- Instagram answers that GraphQL GET with `401` `{"message":"Please wait a few minutes before you try again.","require_login":true}`. So the Instagram scraper doesn't work as it is.
- Instagram's own logged-out web page sends this query as a POST with tokens taken from the page (`lsd`, the web app ID). Copying that wasn't tested: it means imitating Instagram's internal web client, the `doc_id` changes every few months, and logged-out requests are rate-limited per IP.
- Twitter wasn't tested live for the same reason.

**Terms of use:** both sites forbid automated collection without their permission (X's terms forbid scraping "in any form, for any purpose" without written consent, and Instagram's forbid collecting data "in an automated way" without permission). This holds whether or not an account is logged in.

**Lower-risk ways to get embeds back:**
- **Link rewriting:** reply with the link rewritten to an embed-fix service, and suppress the original embed. For X: `fxtwitter.com` / `fixupx.com`; for Instagram, services like `kkinstagram.com` come and go.
  - Discord then builds the embed itself, and the bot fetches nothing.
  - This is a few lines in `InstagramEmbedFeature` / a revived `!twt`, and needs no scraper or browser. The catch is relying on a third-party service.
- **Official APIs:** neither fits the "download and re-upload" design.
  - The X API's read access is paid, with no reasonable tier for a hobby bot.
  - Instagram's oEmbed needs a registered Meta app with an app access token, and returns embed HTML, not media files.

**If the scrapers are revived anyway, fix these first:**
- `InstaScraper.ExtractFromUrl` cuts the shortcode at the first `/` of the last segment. A link without a trailing slash (`/p/ABC`, which `UrlTools.LinkSearch` produces when it strips a `?igsh=…` query) therefore throws `ArgumentOutOfRangeException`.
- `InstaScraper.GetMediaUris` sends every carousel item as an image, so videos inside a carousel arrive as thumbnails (the video branch is commented out).
- `TwitterScraper.GetMediaUris` takes `VideoInfo.Variants[^1]`, which isn't necessarily the best MP4 (the variants include an `.m3u8` playlist).
  - Pick the `video/mp4` variant with the highest bitrate that fits Discord's upload limit.
  - It also returns a list that is always empty, which no caller uses.
- `TwitterScraper.ModifyImageUrl`: `url.Split(".").Length > 1` is always true for `https://pbs.twimg.com/...`, so the size and format logic after it never runs.
- `TwitterScraper.ExtractFromUrl` calls `DeleteCookieAsync()` without arguments, which deletes nothing.
- Posts X marks as sensitive (`NsfwLoggedOut`) can't be seen logged out at all.
- `UrlTools.SanitizeText`, which puts the links in a caption in angle brackets so Discord doesn't embed them, brackets a link twice (`<<https://x.com/p>>`) when it's already bracketed or appears twice: `Replace` changes every copy, and the next pass finds the copy again with the `>` attached (found with a probe 2026-11-23). Only these two embeds use it.

## 5. MainDB as an SDK-style SQL project (investigated 2026-11-19, not started)

SQL projects have a newer format: SDK-style projects built on the `Microsoft.Build.Sql` SDK, which do for `.sqlproj` what SDK-style projects did for `.csproj`. The SDK is generally available (latest stable 2.3.0, 2026-09-17, needs the .NET 8 SDK or later). Microsoft calls it "the format that will be supported in the future" ([overview](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/sql-database-projects)). `MainDB` is in the original SSDT format.

**What it would bring here:**
- `dotnet build` builds `MainDB.dacpac`, so the whole solution would build from the command line. CLAUDE.md's "build the projects rather than the `.slnx`" would no longer be needed.
- The LocalDB tests could create the real schema from that dacpac instead of from the scaffolded model (CLAUDE.md "Tests"). Today that needs a Visual Studio build first.
- `.sql` files in the project folder are included by default, so a new table needs no project-file edit.
- Probably ends Test Explorer's warning "No test is available in `MainDB\obj\Debug\MainDB.dll`" (investigated 2026-11-19). Unverified.
  - The warning is harmless, and no project setting stops it. Visual Studio chooses which projects to scan by its own rules, which the vstest maintainers say they can't change ([microsoft/vstest#2130](https://github.com/microsoft/vstest/issues/2130)). A 2023 comment there says `<IsTestProject>false</IsTestProject>` and `<TestProject>false</TestProject>` don't stop the scan.
  - The `TestContainer` capability decides this only for SDK-style projects, which is why the conversion would probably end it.

**Which tools can open it (checked 2026-11-19; the dev PC has Visual Studio Community 2026 18.12 and SSMS 22.12):**
- **Visual Studio 2026 can't.** It only supports the original format ([SSDT SDK-style page](https://learn.microsoft.com/en-us/sql/ssdt/sql-server-data-tools-sdk-style)).
  - Microsoft's [March 2026 SSMS post](https://techcommunity.microsoft.com/blog/azuresqlblog/database-devops-preview-in-ssms-22-4-1/4503858) says support in 2026 "is not yet on the roadmap". A July 2026 Microsoft reply under it says the Visual Studio 2022 preview work was paused because of conflicting changes in 2026, and that the item is under review. The roadmap is at aka.ms/sqlprojects-roadmap.
  - After a conversion, Visual Studio 2026 would probably show `MainDB` as unloaded in the solution (untested). The bot projects aren't affected.
- **SSMS 22.4 and later can,** through the Database DevOps workload (preview) ([SSMS docs](https://learn.microsoft.com/en-us/ssms/database-devops)). It opens SDK-style projects only, with `Microsoft.Build.Sql` 2.1.0 or later.
  - The dev PC's SSMS doesn't have that workload. To add it: Visual Studio Installer → Modify on SSMS 22 → Workloads.
  - It can build, publish to a server or generate a script, and it handles the post-deployment script, SQLCMD variables and code analysis.
  - It has no table designer and no rename/refactoring, and it can't create publish profiles. The docs don't say whether it reads existing ones.
  - Schema compare: Microsoft's [tools table](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/sql-projects-tools) says yes, the March post says it's coming.
- **VS Code can** (SQL Database Projects extension). It opens both formats, creates publish profiles and has schema compare, but has no table designer.
- **Visual Studio 2022 can,** with the SDK-style preview component. That would mean a second Visual Studio install just for this.

**What `MainDB` uses, and how it would carry over (checked 2026-11-19):**
- The 21 table files are `<Build Include>` items. They would be removed, because the default glob picks the files up.
- The insert scripts under `Post-deployment/` and the archived `DB Patch/Patched/` scripts are `<None>` items. The default glob would compile them into the model, so they need `<Build Remove="…" />` (check with the first build).
- Keep as they are, per the convert guide: `PostDeploy`, the three publish profiles, `MainDB.refactorlog` and the `BuildConfiguration` SQLCMD variable.
- No SQLCLR code and no database references, so the format's known gaps don't apply.
- Patch scripts come from SSDT publish in Visual Studio today. Without it, `SqlPackage /Action:Script /SourceFile:MainDB.dacpac /Profile:Main_Release.publish.xml` should produce them from the same profiles. Untested. SSMS's Publish → Generate Script does the same from its dialog.

**How:** Microsoft's [convert guide](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/howto/convert-original-sql-project) has these steps:
1. Back up the `.sqlproj`, and keep a dacpac built from the original.
2. Add `<Sdk Name="Microsoft.Build.Sql" Version="…" />`.
3. Remove the `<Import>` lines, the `Properties` folder entry and the `<Build Include>` items.
4. Change the project type to `{42EA0DBD-9CF1-443E-919E-BE9C484E4577}`. The guide says to edit the GUID in the `.sln`; the solution is a `.slnx` now (since 2026-12-08), where this is `Type="42EA0DBD-9CF1-443E-919E-BE9C484E4577"` on the `MainDB` project element. Without a `Type`, the `.sqlproj` extension means the original format.
5. Build, then compare the two dacpacs with `DacpacVerify` (`dotnet tool install --global Microsoft.DacpacVerify --prerelease`). That check covers the schema model, not the post-deployment script, refactorlog or project settings, so compare those by eye.

**When to revisit:** when Visual Studio 2026 supports SDK-style SQL projects. It could happen sooner if SSMS's Database DevOps workload covers the schema work: try it on a converted copy of `MainDB` first. Check that it builds the same dacpac, that Generate Script makes a patch from the existing profiles, and that editing tables as scripts without the designer is acceptable. A community SDK, `MSBuild.Sdk.SqlProj`, also builds dacpacs with `dotnet build`. Not looked at.

## 6. Deployment and CI/CD (noted 2026-11-24, not started)

There is no pipeline yet: the build, the tests and the deploy to the live server (Windows Server 2022) are done by hand, and database patches are published from Visual Studio with the `Main_Release` profile. The goal is an automatic build and test on every push, and eventually a repeatable deploy. (The dev PC has an empty, untracked `.github/workflows` folder from 2024.)

To work out:
- **CI:** GitHub Actions, since the repository is on GitHub, on a Windows runner (the projects target `net11.0-windows`):
  - build the four projects (not the `.slnx`, see CLAUDE.md "Commands"), run `dotnet format --verify-no-changes` for each, the BOM check and the tests
  - the `Integration/Database/` tests need LocalDB: check whether the runner image has it, install it in the job, or leave those tests to the dev PC
  - `MainDB` only builds with Visual Studio's SSDT; §5 (SDK-style) would let CI build its dacpac too
- **Deploy:** `dotnet publish` the bot for `win-x64` as the build's artifact. On the server: stop the bot, replace its folder while keeping `Assets/config.json` and `Logs/`, start it again, and keep the previous folder to go back to.
  - The bot is a WPF window, not a service, so it has to start in a logged-on user's session (a scheduled task at logon, for example).
  - The two obvious routes are a script the dev PC runs against the server, or a self-hosted runner on the server. GitHub advises against self-hosted runners for public repositories, because a pull request from a fork could run code on the machine.
- **Database patches:** `SqlPackage` (`/Action:Script` or `/Action:Publish` with `Main_Release.publish.xml`) could replace the Visual Studio step, with the script still archived as `Patch_N.sql`.
- **Secrets:** the config with the token and API keys stays on the server. Building and testing need none of it (the tests use `TestConfig`).
- **The server's requirements** (the .NET Desktop Runtime, the Visual C++ runtime, the fonts) are in the README; a deploy could check them first.

## 7. The background loops on `PeriodicTimer` and `Task.Run` (investigated 2026-12-08, not started)

Three loops start in an older way:
- **The scheduler** (`App.xaml.cs`): a `System.Timers.Timer` raises `OnTimedEvent`, an `async void` handler, every minute on the thread pool, whether or not the previous tick has finished. A tick that runs longer than a minute (a reconnect, the 06:00 birthdays and polls, slow reminder DMs) overlaps the next one, so two ticks can run `ReminderFeature` or `UnmuteFeature` at the same time.
- **The diagnostics** (`BotWindow`, with `show_diagnostics` on): the same pattern every second. Each `ProcessTools.GetStatistics` call creates five performance counters and waits 500 ms, so calls can pile up.
- **The Twitch monitor:** `App.OnStartup` starts a `Thread` for `StartTwitchMonitor`, an `async void` method. The thread lasts only until the first `await` in `TwitchAPI.Start` (after the blocking `twitchCLI.GenerateToken()`); the monitor runs on the thread pool after that, and nothing uses `twitchThread` again.

The current way:
- An `async` loop over `PeriodicTimer` with the injected clock (`new PeriodicTimer(interval, timeProvider)`), as KecskeProjectsSite's `FirewallRuleExpirationWatcher` does. It never overlaps runs (a tick that comes during a run is handled when the run ends), stops through a `CancellationToken` at shutdown instead of `mainTimer.Stop()`, and with `FakeTimeProvider` a test could drive a whole tick by moving the clock. Today only `ScheduleTools.DueAt` is tested.
- `Task.Run` for the Twitch monitor, with `StartTwitchMonitor` returning a `Task`: the blocking token call stays off the UI thread, and the `try`/`catch` stays.

**Before switching the scheduler:** `DueAt` matches the exact minute (00:00, 06:00, 08:00), which relies on a tick in every minute. With `PeriodicTimer`, a run longer than a minute merges the missed ticks into one, so the 06:00 tick could come at 06:01 and that day's tasks would be skipped. `DueAt` would need the previous tick's time and return what fell due since then, which also covers a tick that drifts past a minute boundary. Today's timer has the opposite trade-off: it doesn't skip a minute, but its ticks can overlap.

Section 8 (the Generic Host) would run these loops as `BackgroundService`s, but this section can be done without it.

## 8. The Generic Host (investigated 2026-12-08, not started)

The bot puts its process together by hand: `Startup.Run()` builds a `ServiceCollection`, `Config` reads `Assets/config.json` through its own `ConfigurationBuilder` behind `IConfig`, logging goes through the bot's own `IBotLogger`, and `App.OnStartup` starts the scheduler timer and the Twitch thread, which `Closing` stops. The current .NET way for a long-running app is the Generic Host (`Host.CreateApplicationBuilder`, package `Microsoft.Extensions.Hosting`). It works in a WPF app too: build and start it in `OnStartup`, stop it in `OnExit`. KecskeProjectsSite's backend runs on its web version (`WebApplication`).

**What it would bring:**
- `BackgroundService` for the scheduler, the diagnostics and the Twitch monitor (section 7), started and stopped by the host, with a cancellation token at shutdown and the host's shutdown timeout in place of `Closing`'s own 3-second wait.
- Configuration with reload built in, and `IOptionsMonitor<T>` for typed settings.
- `ILogger<T>`, which EF Core and the host log through, with the window and the log file as logging providers (KecskeProjectsSite's `AddFileLogger` is such a provider).

**What has to carry over:**
- `Config`'s guarantees: a missing value reads as `""`, `[]` or an empty dictionary, never null, and a missing file is created empty. `IConfig` can stay, as a wrapper over the host's configuration.
- `IBotLogger` lives in `DatabaseORM` and has the bot's own channels (`Query`, `Client`, `Audio`, `MesUser`/`MesOther`, `ConsoleOnly`/`LogOnly`). It can stay as it is, or become a thin layer over `ILogger` with categories.
- `Startup.ConfigureServices(IServiceCollection)` stays separate from building the host, so `TestHost` keeps reusing the real registrations, as KecskeProjectsSite's `Program.ConfigureServices` does.

**Steps:** the host first, keeping `IConfig` and `IBotLogger`; then section 7's loops as `BackgroundService`s; `ILogger` and options only if wanted.

## 9. What .NET 11 can still bring (investigated 2026-12-08, not started)

The move to `net11.0` needed no code changes, and most of .NET 11's gains (the JIT, the GC, EF's query work) come without any. These three need a step of their own. What .NET 11 has that doesn't apply here is in `decisions.md`.

**Check the live SQL Server first.** EF Core 11's `UseSqlServer` assumes SQL Server 2022 (compatibility level 160; EF Core 10 assumed 150), and with it writes SQL that an older server, or a database at a lower level, rejects, such as `LEAST`/`GREATEST` for `Math.Min`/`Math.Max`. The tests can't catch this, because the dev PC's LocalDB is 17.0 (SQL Server 2025). `DatabaseORM` has no `Math.Min`/`Math.Max`, so probably nothing changes. On the server (adjust the instance name):
```powershell
sqlcmd -S . -E -Q "SELECT SERVERPROPERTY('ProductVersion') AS version; SELECT name, compatibility_level FROM sys.databases WHERE database_id > 4"
```
A version of 16 or higher with the bot's database at level 160 or higher needs nothing. Otherwise pass `sqlServerOptions => sqlServerOptions.UseCompatibilityLevel(150)` (or the database's level) to `UseSqlServer` in `DatabaseORM/DatabaseStartup.cs`. ([EF Core 11 breaking changes](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-11.0/breaking-changes))

**Runtime async.** .NET 11 can run `async` methods in the runtime itself instead of through the state machines the compiler builds for them. It is opt-in: the bot's assembly still has 439 state machines. One line in `Directory.Build.props` turns it on for every project: `<Features>runtime-async=on</Features>`.
- Stack traces of exceptions from async code lose the state-machine frames, which shortens what `logger.Error(location, ex)` writes to the log.
- It allocates less per `await`.
- It goes back off by removing the line. After turning it on, run the tests and read the log for a while. ([.NET 11 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime))

**`Process.RunAndCaptureTextAsync` for the Twitch CLI.** `TwitchCLI.GenerateToken` and `GetChannel` each start `cmd.exe` with both output streams redirected, read one of them to the end (`StandardError` and `StandardOutput` in turn) and wait for the exit. .NET 11's new helper does this in one awaitable call and reads both streams together.
- Reading only one of two redirected streams can hang if the other fills its buffer. Unlikely with `twitch.exe`'s short output.
- An async `GenerateToken` would stop the token call blocking a thread at start-up (section 7).
- `ITwitchCLI` and its callers would become async.
- Only the method's name is known (the [.NET 11 libraries page](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/libraries)); check its signature before starting.

## Minor improvements

- **Last.fm top tags:** a new command for `user.getTopTags`. That endpoint has no period or pagination.
- **YouTube playlist start point:** let the user choose which song or index a playlist import starts from (`YoutubeAPI.PlaylistSearch`). It currently always takes the first page of 50 (`MaxResults`).
- **YouTube search matching:** look into a similarity or points-based ranking of search results, beyond the current channel and filter-word filtering in `YoutubeAPI.FilteredResults`. It first came up searching for "Withcha" by Apink.
- **A fuller README (noted 2026-11-24):** `README.md` covers what the bot is, the requirements, the external files and how to build, run and test it. A rework could add:
  - what each feature does, with the commands (`!help` lists them from the modules' `[Summary]`), and perhaps screenshots of the window and of the bias game, who-knows and bonk images
  - `config.json` key by key: what each one is for, and where to get the token, the Spotify, Last.fm and Twitch credentials and the YouTube keys
  - setting up the database: publishing `MainDB` to a new server, and the `ChannelType` rows its post-deployment script adds
  - a first run on a new machine (the .NET Desktop Runtime, the Visual C++ runtime, the fonts, Chrome's first download) and updating the external files (yt-dlp, and `libdave.dll`'s pin)
  - how the projects fit together, for a reader who doesn't read CLAUDE.md

## Feature ideas

- Halloween game
- Blackjack game
- Christmas game
- A command that counts a user's messages or files

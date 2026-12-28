![RailRoute — Indian Railways journey planner by Garv Tandon](docs/railroute-header.svg)

**What if the direct train is full?** RailRoute looks for a journey you can make by changing trains. It finds intermediate stations, builds possible connections and checks fares and seat availability in batches.

> [!IMPORTANT]
> **Live railway lookups are currently offline.** The [deployed interface](https://railroute-project.vercel.app) may show cached or sample results. Verify schedules, fares and availability with Indian Railways before travelling.

## Follow a search through the code

Imagine you want to travel from Jaipur to Patna. A connection via Agra might look promising on a map. You still need to check that the second train leaves after you arrive, that you have time to change trains and that both legs have seats. This is an illustrative example, not a verified itinerary.

| Step | What to look for |
| --- | --- |
| [Find connections](src/app/api/search-split-candidates/route.ts) | How the planner generates possible journeys through intermediate stations. |
| [Check the legs](src/app/api/search-split-enrich/route.ts) | How the API limits each request to 30 candidates before checking availability. |
| [Compare options](src/app/api/search-split/route.ts) | Where the planner brings together split journeys, multi-leg options and comfort scoring. |
| [Check the source](src/lib/confidence.ts) | How the app distinguishes live, cached, fallback, mock and unavailable data. |

The key design decision was to separate **finding a connection** from **confirming a seat**. A route can be worth exploring even when the provider cannot confirm availability. The source label tells you how to interpret the result.

## Inside the app

- **Search** · Direct trains, two-leg connections and three-leg alternatives, with station lookup by name or code.
- **Journey details** · Route maps, fare comparisons, seat checks and train status. Live features depend on provider access.
- **Stack** · Next.js 16 App Router, TypeScript, Tailwind CSS, Prisma and SQLite. See [dependencies](package.json) and the [database schema](prisma/schema.prisma).

## Run locally

Install Node.js and npm, then clone the repository.

```bash
git clone https://github.com/garv-sys/railroute-project.git
cd railroute-project
npm install
cp .env.example .env
```

In your local `.env`, set `DATABASE_URL="file:./dev.db"`. See [the environment template](.env.example) for the provider settings. Keep credentials out of version control. Running the interface locally does not restore the live feed.

```bash
npx prisma generate
npx prisma migrate dev
npm run dev
```

Open [localhost:3000](http://localhost:3000). Run `npm run lint` to check the code.

<details>
<summary>Optional services with Docker</summary>

Run `docker compose up -d` to start PostgreSQL on port 5432 and Redis on port 6379. The checked-in Prisma schema uses SQLite. Starting the containers alone does not switch the application to PostgreSQL.

</details>

---

Built by [Garv Tandon](https://github.com/garv-sys) · [LinkedIn](https://www.linkedin.com/in/garv-tandon-6b8667295/) · [LeetCode](https://leetcode.com/u/GARV23XYZ/)

# Travel CDP Control Room

一个独立的旅行行业用户档案 / CDP / Agent Demo 项目，用来演示从 OTA 原始行为数据到用户画像沉淀，再到下游 Agent 消费的完整链路。

这个项目最初源于一个更大的 monorepo，现在已经被拆成一个单独仓库，开箱即可运行，不依赖任何外部数据库、登录系统或真实第三方接口。

## What It Shows

- `Source Intake -> Schema Mapping Agent -> Identity Resolver -> Enrichment Agent -> Profile Synthesizer -> QA Agent -> Context Publisher -> Reco/Service Agent`
- 3 个典型 persona：高频商旅用户、价格敏感家庭出游用户、高端休闲度假用户
- 完整 Journey 流程回放，支持 `Play / Pause / Replay / Skip to End`
- 用户画像详情、evidence 证据链、trait confidence 和 freshness
- 下游 `Recommendation Agent` / `Support Agent` 对 `Agent Context Pack` 的消费效果
- `Overview`、`Journey`、`Profiles`、`Agent Lab`、`Segments`、`Evaluation Center` 六个页面

## Screenshots

### Journey

![Journey](./docs/screenshots/journey.png)

### Profiles

![Profiles](./docs/screenshots/profiles.png)

### Agent Lab

![Agent Lab](./docs/screenshots/agent-lab.png)

## Stack

- Next.js 16
- React 19
- Tailwind CSS 4
- Zustand
- Zod
- Bun

## Run Locally

```bash
bun install
bun run dev
```

默认访问地址：

- [http://127.0.0.1:3003/journey](http://127.0.0.1:3003/journey)

## Scripts

```bash
bun run dev
bun run build
bun run start
bun run check-types
bun run test
```

## Project Structure

```text
app/                 Next.js App Router pages and demo APIs
components/          Dashboard pages and reusable UI blocks
lib/demo-data.ts     Seed personas, schemas, pipeline graph, mock engine
lib/demo/            Client helpers and server-side run store
stores/              Local playback and persona state
docs/screenshots/    README screenshots
```

## API Routes

- `GET /api/demo/catalog`
- `POST /api/demo/run`
- `GET /api/demo/runs/:runId`
- `POST /api/demo/agent-query`

## Notes

- 所有数据都来自确定性种子数据和 mock pipeline runner
- 这是一个偏演示和评审用途的产品原型，不是生产级 CDP 后端
- 后续可以继续把 mock engine 替换成真实 ingestion、profile synthesis 和 agent orchestration

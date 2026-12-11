# Hi, I'm Einstein John

I'm a backend developer who likes building the parts of software nobody sees until they break.

**What I enjoy most:**

- **Making things that don't fall over.** Transactions, retries, webhooks that are safe to receive twice, and errors you can actually see.
- **Figuring out why something is slow.** Tracing a request, finding what it's waiting on, and fixing it.
- **Building small tools to fix an annoying problem.** If I keep doing something by hand, I'd rather write the thing that does it for me.

Girne, North Cyprus · [damtowise.xyz](https://damtowise.xyz/)

---

## Tools I built to fix a problem

**[Compression_service](https://github.com/einstein-john/Compression_service)**
Upload any file and get a smaller one back. It detects the real file type from its bytes, picks a strategy (sharp for images, Ghostscript for PDFs, ffmpeg for video), streams the result back and never leaves temp files on disk.
`TypeScript` `Express` `sharp` `ffmpeg` `Docker`

**[api-scanner](https://github.com/einstein-john/api-scanner)**
API specs and the APIs behind them drift apart quietly. Point this at an OpenAPI spec and it calls every endpoint for real, checks each response against the schema, flags slow endpoints, and warns about foreign key designs that lead to N+1 requests. It also exports Postman and Insomnia collections.
`TypeScript` `Node.js` `OpenAPI` `Ajv` `Docker`

**[finny](https://github.com/einstein-john/finny)**
An offline-first budgeting app where you can just type "spent 12 on lunch yesterday". Data stays on the phone, it handles several currencies, reads receipts, and every chat command is a draft you confirm before it's saved.
`TypeScript` `React Native` `Expo`

## Bigger builds

**[fitloka-backend](https://github.com/einstein-john/fitloka-backend)** + **[fitlocka-frontend](https://github.com/einstein-john/fitlocka-frontend)**
A full shop: catalog, carts, orders and payments, built to own a whole backend end to end. Orders and their line items are saved in one transaction, stock can't go below zero, the payment webhook is safe to receive twice, and requests are traced with OpenTelemetry.
`TypeScript` `Express` `PostgreSQL` `Sequelize` `React`

**[damtowise](https://github.com/einstein-john/damtowise)**
My portfolio site, with a write-up for each project covering how it works and what I'd fix next.
`React` `Vite` `Tailwind`

## From the archive

Older projects from university, kept here because I still like them:

- **[adminApp](https://github.com/einstein-john/adminApp)**: a React Native app that talks to an Arduino over Bluetooth to manage a baggage handling system. Part of my final year project.
- **[CPU_scheduler](https://github.com/einstein-john/CPU_scheduler)**: a CPU scheduling simulator in C++ with FCFS, SJF, priority and round robin.
- **[matrixMultiplication_with_multiple_threads](https://github.com/einstein-john/matrixMultiplication_with_multiple_threads)**: splits a matrix multiplication across threads in Java.
- **[a-star-with-linkedlist](https://github.com/einstein-john/a-star-with-linkedlist)**: A* search in C++ on a hand-built tree.
- **[javaChat](https://github.com/einstein-john/javaChat)**: a chat client and server in Java over UDP.
- **[dailyQuotes](https://github.com/einstein-john/dailyQuotes)**: an Android app in Kotlin that shows a random quote from a local database.

## What I work with

<img src="https://skillicons.dev/icons?i=ts,nodejs,express,postgres,mysql,redis,docker,java,kotlin,cpp,react&perline=11" alt="TypeScript, Node.js, Express, PostgreSQL, MySQL, Redis, Docker, Java, Kotlin, C++, React Native" />

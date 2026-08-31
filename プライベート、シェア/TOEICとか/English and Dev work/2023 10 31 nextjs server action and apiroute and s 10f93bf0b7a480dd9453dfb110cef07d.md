# 2023/10/31 nextjs server action and apiroute and summary of prisma (1)

## Description for Next.js API-route

There is why we need "API-route" and how to use this in Next.js(over v12).

[https://chat.openai.com/c/748d124a-b5cd-4b6f-8dd9-cd558f94f45d](https://chat.openai.com/c/748d124a-b5cd-4b6f-8dd9-cd558f94f45d)

### memo:

- "API route" has advantage in serverless architecture.
- "API route" is like a server.
- "When I call lambda-function in AWS, Call through "API-route" to lambda-function.(for security, ex. Auth info only has in Next.js server)
- that is secure. the user can't download any source file from API-route.
API-route is executed in server. so we don't have to consider for CORS error and Security.
it can have the logic between calling api's before and after.

What is "Server actions / functions (experimental)" in Next.js 13?
it's nomal function that ran in server.
advantage

- user doesn't download the server function(in build time, server function is set apart from client component)

memo
[https://www.descope.com/blog/post/nextjs12-vs-nextjs13](https://www.descope.com/blog/post/nextjs12-vs-nextjs13)

## What is prisma?

- what is prisma?
The ORM for Node.js Project.(or using with typescript)
Prisma provide Auto-generated and type-safe query builder(and runner)
moreover, easiler migration system.

### Words

```
prefer
occer
present
represent
i.e.
instead of
latin
apart from
preserve
accept
as well
achieve
introduces
essentially

This is HAR that's means "Hit And Run"

```
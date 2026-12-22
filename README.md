# Tan Start Start From Scratch

Stopped developing this code 2026-21.22
because Tan Stack Start
does not support mdx directly and I want to use mdx.
You can indirectly add support by STARTING with the commands
noted below but there is a chance that is could break at
any point.

```bash
npm install @mdx-js/rollup @mdx-js/react
```

## Code History

Followed the following to create this code.

- [Tan Stack Build From Scratch](https://tanstack.com/start/latest/docs/framework/react/build-from-scratch)

## Creation History

```bash
mkdir tanstartfromscratch
cd tanstartfromscratch/
npm init -y
# create tsconfig.json
npm i @tanstack/react-start @tanstack/react-router
npm i react react-dom
npm i -D vite @vitejs/plugin-react
npm i -D typescript @types/react @types/react-dom @types/node
# create vite.config.ts
npm install tailwindcss @tailwindcss/vite
# https://tanstack.com/start/latest/docs/framework/react/guide/rendering-markdown
npm install @tanstack/markdown
npm install -D @content-collections/core @content-collections/vite zod
npm install @tanstack/highlight
```

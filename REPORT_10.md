# 第10回 Webエンジニアリング演習 レポート
## 学籍番号
4724225
## URLとファイルの対応
URLの末尾を/todosにするとそれに対応するapp/todos/page.tsxの内容が表示される。

export default function TodosPage() {
    return (
        <main>
            <h1>一覧表示について</h1>
            <p>一覧を作り表示します。</p>
        </main>
    );
}

実際に表示が確認できた。
## layoutとchildrenの役割
Next.jsがURLからpageを選び、layoutの中へ組み込む。共通のナビゲーションはlayoutに記述する。共通の外枠のこと。
childrenは選ばれたpageの表示をし、URLを変えると中身が変わる。

import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">Todos</Link>
          </nav>
        </header>
        {children}
      </body>
    </html>
  );
}

「Todos」というリンクが追加され、クリックすることで内容のみがTodosの表示に切り替わった。
## 3ページの動作確認
"Home","About","Todos"というリンクがページ上部に表示されており、クリックすることで外枠のレイアウトを変えずに内容の表示のみ切り替わる。

export default function HomePage() {
  return (
    <main>
      <h1>Web Engineering TODO</h1>
      <p>Next.jsでTODOアプリを少しずつ作る。</p>
    </main>
  );
}

export default function AboutPage() {
    return (
        <main>
            <h1>このアプリについて</h1>
            <p>TypeScriptとNext.jsの基本を学ぶためのTODOアプリです。</p>
        </main>
    );
}

export default function TodosPage() {
    return (
        <main>
            <h1>一覧表示について</h1>
            <p>一覧を作り表示します。</p>
        </main>
    );
}

import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">Todos</Link>
          </nav>
        </header>
        {children}
      </body>
    </html>
  );
}

"Todos"の画面のコピー
Home
About
Todos
このアプリについて
このアプリについて
TypeScriptとNext.jsの基本を学ぶためのTODOアプリです。

@4724225 ➜ /workspaces/web-eng-todo-app (class-10-routing) $ pnpm exec next typegen
Generating route types...
✓ Types generated successfully
@4724225 ➜ /workspaces/web-eng-todo-app (class-10-routing) $ pnpm exec tsc --noEmit
@4724225 ➜ /workspaces/web-eng-todo-app (class-10-routing) $ pnpm run lint
$ eslint
@4724225 ➜ /workspaces/web-eng-todo-app (class-10-routing) $ pnpm run build
$ next build
▲ Next.js 16.3.1 (Turbopack)
✓ Running next.config.ts took 42ms
Attention: Next.js now collects completely anonymous telemetry regarding usage.
This information is used to shape Next.js' roadmap and prioritize features.
You can learn more, including how to opt-out if you'd not like to participate in this anonymous program, by visiting the following URL:
https://nextjs.org/telemetry


  Creating an optimized production build ...
✓ Compiled successfully in 11.4s
✓ Finished TypeScript in 3.2s    
✓ Collecting page data using 1 worker in 419ms    
✓ Generating static pages using 1 worker (6/6) in 178ms
✓ Finalizing page optimization in 7ms    

Route (app)
┌ ○ /
├ ○ /_not-found
├ ○ /about
└ ○ /todos


○  (Static)  prerendered as static content
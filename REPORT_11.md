# 第11回 Webエンジニアリング演習 レポート
## 学籍番号
4724225
## ServerとClientの分担図
Server
  `TodosPage` (`app/todos/page.tsx`): 仮データ `todos` を用意し、`AddTodoForm` と `TodoList` を配置
  `TodoList` (`app/todos/components/TodoList.tsx`): `todos` 配列を `map` で展開し、`TodoItem` に渡す
  `TodoItem` (`app/todos/components/TodoItem.tsx`): タイトルと完了状態を表示し、`ToggleButton` へ `id` と `completed` を渡す
Client
  `AddTodoForm` (`app/todos/components/AddTodoForm.tsx`): `useState` で入力中の文字列 `title` を保持・更新
  `ToggleButton` (`app/todos/components/ToggleButton.tsx`): `onClick` でクリックを受け取り、対象の `id` をブラウザのConsoleへ出力
## Propsの型と境界を置いた理由
"use client";

type ToggleButtonProps = {
  id: number;
  completed: boolean;
};

全体の表示に必要なボタン部分だけにした方が送信するのを最小限に抑えられるから
Propsの型は数値型と真偽値の型のみ
## 入力とクリックの確認
画面を表示し、「Next.jsを学ぶ : 完了」、「実行場所を分ける : 未完了」と入力フォームが表示されることを確認

入力欄に文字を打ち込むと「入力中:」の表示が変わり、ページ再読み込みで戻ることを確認

最初に「未完了に戻す」ボタンを押すと開発ツールのConsoleに 1と表示、2件目の「完了にする」ボタンを押すとConsoleに 2 が表示されることを確認

一時的に id へ文字列を渡すとエラーが発生することを確認
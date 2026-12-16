# 箸しらべ UI（Next.js / TypeScript）

確定済みのUIデザイン（全20画面）の実装です。

    npm install
    npm run build && npm start     # http://localhost:3000 → /screens/01_Home へ
    npm run dev                    # 開発用

各画面は `/screens/<ファイル名>`（例: `/screens/12_Recording`）で、390×844 で表示されます。

- `components/screens.tsx` 20画面（画面遷移順）
- `components/ui.tsx` ボタン・チップ・パネルなど共通部品
- `components/Camera.tsx` カメラ映像（イラスト）。実機ではここにカメラ映像が入ります
- `lib/tokens.ts` 色・フォント

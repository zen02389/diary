* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: "Hiragino Kaku Gothic ProN", "Hiragino Sans", "Meiryo", "Yu Gothic", sans-serif;
  background-color: #f8fafc;
  color: #1e293b;
  line-height: 1.7;
  padding: 40px 20px;
}

.container {
  max-width: 820px;
  margin: 0 auto;
}

/* タイトル「珍しいもの」（薄い青色の背景） */
header {
  text-align: center;
  margin-bottom: 36px;
}

h1 {
  background-color: #e6f2ff;
  color: #1e3a8a;
  font-size: 1.75rem;
  font-weight: 700;
  padding: 14px 32px;
  border-radius: 10px;
  display: inline-block;
  letter-spacing: 0.05em;
}

/* カード */
.card {
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 28px;
  margin-bottom: 32px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.03);
}

/* 各アイテムのタイトル（薄い青色の背景） */
.card-title {
  background-color: #eef7ff;
  color: #1e3a8a;
  font-size: 1.3rem;
  font-weight: 700;
  padding: 8px 16px;
  border-left: 4px solid #60a5fa;
  border-radius: 4px;
  margin-bottom: 20px;
}

/* 写真2枚を左右に並べる設定 */
.photo-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 20px;
}

/* 写真を入れる枠のサイズ制限 */
.photo-box {
  width: 100%;
  aspect-ratio: 4 / 3;
  background-color: #f1f5f9;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  overflow: hidden;
}

/* 写真自体のサイズを枠にぴったり合わせる */
.photo-box img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* コメント欄 */
.comment-area {
  background-color: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 14px 16px;
  font-size: 0.95rem;
  color: #334155;
  min-height: 70px;
}

/* スマホ画面（横幅600px以下）では写真を縦1列に並べる */
@media (max-width: 600px) {
  .photo-grid {
    grid-template-columns: 1fr;
  }
}

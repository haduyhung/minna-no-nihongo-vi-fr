# minna-no-nihongo-vi-fr

Dữ liệu từ vựng toàn bộ giáo trình **Minna no Nihongo Sơ cấp I & II** (みんなの日本語 初級 I・II) dưới dạng JavaScript, hỗ trợ ba ngôn ngữ: **Tiếng Việt**, **Tiếng Anh** và **Tiếng Pháp**.

---

## 📦 Cài đặt

```bash
# Clone về dùng trực tiếp
git clone https://github.com/<your-username>/minna-no-nihongo-vi-fr.git
```

Hoặc copy file `index.js` vào dự án của bạn.

---

## 🚀 Sử dụng

```js
const minnaNoNihongo = require('./index.js');

const { lessons } = minnaNoNihongo;

// Lấy tất cả bài
console.log(lessons.length); // 50

// Lấy bài 1
const lesson1 = lessons.find(l => l.id === 1);
console.log(lesson1.words[0]);
// {
//   id: [1, 1],
//   edition: [1, 2],
//   kanji: null,
//   kana: "わたし",
//   romaji: "watashi",
//   meaning: { en: "I", fr: "je, moi", vi: "TÔI" }
// }

// Lọc từ theo bài
const words = lessons.find(l => l.id === 6).words;
words.forEach(w => {
  console.log(`${w.kana} — ${w.meaning.vi}`);
});
```

---

## 📐 Cấu trúc dữ liệu

```js
{
  lessons: [
    {
      id: 1,              // Số bài (1–50)
      key: "lesson-01",
      words: [
        {
          id: [1, 1],       // [bài, số thứ tự từ]
          edition: [1, 2],  // Xuất hiện ở ấn bản nào (1, 2 hoặc cả hai)
          kanji: null,      // Chữ Hán (null nếu không có)
          kana: "わたし",
          romaji: "watashi",
          meaning: {
            en: "I",
            fr: "je, moi",
            vi: "TÔI"
          }
        }
      ]
    }
  ]
}
```

---

## 📊 Thống kê

| | |
|---|---|
| Tổng số bài | 50 |
| Tổng số từ | 2,692 |
| Ngôn ngữ hỗ trợ | Tiếng Việt (`vi`), Tiếng Anh (`en`), Tiếng Pháp (`fr`) |
| Nguồn | Minna no Nihongo Sơ cấp I & II (3A Network) |

---

## 📚 Nguồn gốc

Dữ liệu gốc từ dự án [MinnaNoDS](https://github.com/vitto4/MinnaNoDS) (định dạng YAML, hỗ trợ `en` + `fr`).  
Bản này được chuyển sang JavaScript và bổ sung dịch nghĩa **Tiếng Việt** (`vi`) cho toàn bộ 2,692 từ.

---

## ⚠️ Lưu ý

Dữ liệu này chỉ phục vụ mục đích **học tập cá nhân**. Nội dung gốc thuộc bản quyền của **3A Network**.

---

## 📄 License

MIT

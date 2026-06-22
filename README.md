# Dataflow Manager

CLI 工具，透過互動式 wizard 管理 SQLite 資料表：匯入 CSV/Excel/JSON、匯出、查看、清除資料。

---

## 安裝

```bash
pip install -e .
python manage.py migrate
```

---

## 使用

```bash
python manage.py dataflow
```

啟動互動式 wizard，依步驟選擇操作：

| 操作 | 說明 |
|------|------|
| 查看資料表 | 分頁瀏覽任一資料表內容 |
| 匯出資料 | 輸出為 CSV / Excel / JSON |
| 匯入檔案 | CSV / Excel / JSON 匯入現有或新建資料表 |
| 清除資料 | 刪除資料表所有資料列 |

支援單一檔案或整個資料夾批次匯入。

---

## 專案結構

```
dataflow/
├── cli.py                      # wizard 主邏輯
├── models.py                   # Django models
├── migrations/                 # DB schema
└── management/commands/        # manage.py dataflow 入口
demo/
├── settings.py                 # Django 設定（DB 路徑等）
└── urls.py
manage.py
```

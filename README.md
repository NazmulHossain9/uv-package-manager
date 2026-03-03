### 🐍 **UV Python কী? (বাংলায় সহজ ব্যাখ্যা)**

**UV** হলো একটি অত্যন্ত দ্রুত Python package manager এবং environment manager, যা তৈরি করেছে Astral।

এটি মূলত Python প্রজেক্টে package install, virtual environment তৈরি এবং dependency manage করার জন্য ব্যবহার হয় — তবে এটা প্রচলিত `pip` বা `venv` এর চেয়ে অনেক দ্রুত।

---

## 🔹 UV কেন ব্যবহার করবেন?

### ১️⃣ অনেক দ্রুত

UV লেখা হয়েছে Rust ভাষায়, তাই এটি `pip` থেকে কয়েকগুণ দ্রুত কাজ করে।

### ২️⃣ একসাথে অনেক কাজ

UV দিয়ে আপনি—

* package install করতে পারবেন
* virtual environment বানাতে পারবেন
* dependency lock করতে পারবেন
* project manage করতে পারবেন

সব এক টুল দিয়ে।

---

## 🔹 pip এর সাথে পার্থক্য

| বিষয়            | pip                | uv                 |
| --------------- | ------------------ | ------------------ |
| গতি             | তুলনামূলক ধীর      | খুব দ্রুত ⚡        |
| Virtual env     | আলাদা `venv` লাগে  | Built-in           |
| Dependency lock | `requirements.txt` | Modern lock system |

---

## 🔹 কিভাবে install করবেন?

Linux / Ubuntu তে:

```bash
curl -Ls https://astral.sh/uv/install.sh | sh
```

---

## 🔹 ব্যবহার উদাহরণ

### নতুন project শুরু:

```bash
uv init myproject
cd myproject
```

### Virtual environment তৈরি:

```bash
uv venv
```

### Package install:

```bash
uv add requests
```

### Run করা:

```bash
uv run main.py
```

---

## 🔹 কার জন্য ভালো?

* যারা Django / Flask প্রজেক্ট করেন
* যারা দ্রুত dependency manage করতে চান
* যারা modern Python workflow চান
* যারা `poetry` বা `pipenv` এর বিকল্প খুঁজছেন

---

## 🔹 সংক্ষেপে

UV হলো:

> ⚡ Fast
> 🧰 All-in-one
> 🐍 Modern Python package manager

---

আপনি যদি **পুরাতন Python project** (যেখানে আগে `pip` + `venv` ব্যবহার করা হয়েছিল) এখন **uv দিয়ে run করতে চান**, তাহলে নিচের পদ্ধতি অনুসরণ করুন 👇

---

## 🐍 ধরি আপনার project এ আছে:

* `requirements.txt`
  অথবা
* `pyproject.toml`

---

# 🔹 Method 1: যদি `requirements.txt` থাকে

### ১️⃣ Project folder এ যান

```bash
cd your_project_folder
```

### ২️⃣ নতুন virtual environment বানান

```bash
uv venv
```

### ৩️⃣ requirements install করুন

```bash
uv pip install -r requirements.txt
```

### ৪️⃣ Project run করুন

```bash
uv run python main.py
```

যদি Django হয়:

```bash
uv run python manage.py runserver
```

---

# 🔹 Method 2: যদি `pyproject.toml` থাকে (Poetry style project)

তাহলে শুধু:

```bash
uv sync
```

তারপর run:

```bash
uv run python main.py
```

---

# 🔹 যদি আগে `.venv` থাকে?

পুরাতন virtualenv থাকলে delete করে নতুন uv environment বানানো ভালো:

```bash
rm -rf venv
rm -rf .venv
uv venv
uv sync
```

---

# 🔥 Bonus (এক লাইনে run করতে চাইলে)

```bash
uv run python main.py
```

এটা automatic environment handle করবে।

---


<div align="center">

<img src="docs/banner.svg" alt="PerformAI – AI əsaslı Performans İdarəetmə Sistemi" width="100%">

<br>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-000000?style=for-the-badge&logo=flask&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Excel_DB-150458?style=for-the-badge&logo=pandas&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Responses_API-412991?style=for-the-badge&logo=openai&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-qrafiklər-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-lokal_quraşdırma-0078D6?style=for-the-badge&logo=windows&logoColor=white)

**Strateji hədəflərdən işçinin yekun balına qədər bütün performans dövrünü bir yerdə idarə edən veb sistem.**
<br>
Hədəflərin kaskadlanması · KPI izləmə · 180° qiymətləndirmə · Kalibrasiya · 9-Box · AI analitika

`Demo versiya` · `Bütün məlumatlar sintetikdir` · `İnterfeys tam Azərbaycan dilindədir`

[Məqsəd](#-layihənin-məqsədi) •
[İmkanlar](#-əsas-imkanlar) •
[Proses](#-performans-axını) •
[Metodologiya](#-metodologiya) •
[Ekranlar](#-ekran-görüntüləri) •
[Texnologiyalar](#-texnologiyalar) •
[Quraşdırma](#-quraşdırma)

</div>

---

## 🎯 Layihənin məqsədi

Bir çox təşkilatda performans idarəetməsi Excel cədvəlləri, e-poçtlar və kağız formalar arasında itir: şirkətin strateji hədəfləri ilə işçinin KPI-ı arasında əlaqə görünmür, rəhbərlər fərqli meyarla qiymət verir, nəticələri təhlil etmək həftələr çəkir.

**PerformAI** bu problemi həll etmək üçün hazırlanıb:

| | Məqsəd | Sistemdə necə həll olunur |
|:-:|---|---|
| 🧭 | **Strategiya ilə icranı birləşdirmək** | Şirkətin 7–8 strateji hədəfi departament hədəflərinə, onlar da işçi KPI-larına bağlanır. İşçinin nəticəsi avtomatik olaraq yuxarı – departament və strateji hədəfin icrasına qalxır. |
| ⚖️ | **Ədalətli və şəffaf qiymətləndirmə** | Yekun bal sabit düsturla, serverdə hesablanır. HR kalibrasiyası rəhbərlərin “yumşaq / sərt” qiymətləndirmə meylini aşkarlayır, hər düzəliş səbəbi ilə qeydə alınır. |
| 🔁 | **Prosesi addım-addım aparmaq** | Menyu və “Növbəti addım” bələdçisi dövrün açılmasından yekun təsdiqə qədər hər addımı sıra ilə göstərir. |
| 🤖 | **Qərar dəstəyi** | AI modulları güclü / zəif tərəfləri, riskləri və inkişaf ehtiyaclarını təhlil edir. **Qərar həmişə HR və rəhbərindir.** |
| 💻 | **Sadə quraşdırma** | Ayrıca verilənlər bazası serveri tələb olunmur: məlumatlar bir Excel faylında saxlanılır, sistem bir `run.bat` ilə işə düşür. |

> Proses məntiqi **SAP SuccessFactors Performance & Goals** modulunun iş axınına uyğun qurulub.

---

## ✨ Əsas imkanlar

<table>
<tr>
<td width="50%" valign="top">

### 🎯 Hədəflər və KPI
- 8 strateji hədəf → 16 departament hədəfi → işçi KPI-ları (kaskad xəritəsi)
- Departament üzrə izləmə: hədəfin icrası və ona bağlı işçilər bir ekranda
- 38 vəzifə profili, vəzifəyə uyğun KPI və hədəflər
- KPI çəkiləri nəzarəti (cəmi 100%), mütənasib yenidən bölgü

</td>
<td width="50%" valign="top">

### 📝 Qiymətləndirmə
- Özünüqiymətləndirmə + rəhbər qiymətləndirməsi (180°)
- 8 kompetensiya, 1–5 şkala, vəzifə üzrə tələb olunan səviyyə
- 7 mərhələli workflow: hədəf təyini → yekun təsdiq
- Hər mərhələ keçidi tarix və icraçı ilə jurnala yazılır

</td>
</tr>
<tr>
<td valign="top">

### ⚖️ Kalibrasiya və istedad
- Departament / rəhbər müqayisəsi, leniency / severity bayraqları
- Səbəbsiz bal düzəlişi qəbul olunmur
- 9-Box istedad matrisi (performans × potensial)
- Fərdi inkişaf planları və icra faizi

</td>
<td valign="top">

### 📊 Analitika və hesabatlar
- Dashboard: reytinq bölgüsü, departament müqayisəsi, workflow
- 6 hesabat növü — **PDF** (Azərbaycan hərfləri ilə) və **CSV**
- 6 AI modulu (Real AI və ya lokal Demo rejim)
- Backup, audit jurnalı, rol əsaslı giriş

</td>
</tr>
</table>

---

## 🔄 Performans axını

```mermaid
flowchart LR
    A([1. Performans dövrü]):::hr --> B[2. Strateji hədəflər<br/>7–8 şirkət hədəfi]:::hr
    B --> C[3. Departament hədəfləri<br/>kaskad]:::hr
    C --> D[4. İşçi KPI-ları<br/>və fərdi hədəflər]:::mgr
    D --> E[5. İzləmə<br/>faktiki nəticələr]:::mgr
    E --> F[6. Qiymətləndirmə<br/>özü + rəhbər]:::emp
    F --> G[7. Kalibrasiya<br/>və yekun təsdiq]:::hr
    G --> H([İnkişaf planı<br/>və 9-Box]):::sys
    E -. avtomatik .-> X{{Departament və strateji<br/>hədəf icrası}}:::sys
    classDef hr fill:#4F3BDB,stroke:#3B2BB5,color:#fff
    classDef mgr fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef emp fill:#FEF3C7,stroke:#B45309,color:#78350F
    classDef sys fill:#E0F2FE,stroke:#0369A1,color:#0C4A6E
```

<details>
<summary><b>🗺️ Rollar üzrə ətraflı proses xəritəsi (HR · Rəhbər · Əməkdaş · Sistem)</b></summary>
<br>
<img src="docs/process-map.png" alt="Proses xəritəsi" width="100%">
</details>

<details>
<summary><b>📖 Əsas anlayışlar sadə dillə</b></summary>
<br>
<img src="docs/concepts.png" alt="Əsas anlayışlar" width="100%">
</details>

---

## 📐 Metodologiya

Sistem **180° qiymətləndirmə** və **çəkili bal** metoduna əsaslanır: ölçülə bilən nəticələr (hədəf və KPI) ilə davranış bacarıqları (kompetensiyalar) bir balda birləşir.

```text
Yekun bal = KPI balı × 50%  +  Kompetensiya × 30%  +  Rəhbər balı × 10%  +  Özünüqiymətləndirmə × 10%
```

| Komponent | Metod | Kim verir | Çəki |
|---|---|---|:-:|
| 🎯 KPI balı | Faktiki nəticə ÷ hədəf × 100 (ən çox 120%), KPI-ların çəkili ortası | Rəhbər / HR nəticəni yazır, sistem hesablayır | **50%** |
| 🧩 Kompetensiya | 8 kompetensiya, 1–5 şkala → 0–100 | Rəhbər | **30%** |
| 👔 Rəhbər balı | 0–100 ümumi qiymət | Rəhbər | **10%** |
| 🙋 Özünüqiymətləndirmə | Eyni 8 kompetensiya, 1–5 şkala | Əməkdaş | **10%** |

<table>
<tr>
<td valign="top">

**Reytinq şkalası**

| Bal | Reytinq |
|:-:|---|
| 90–100 | 🟣 Müstəsna |
| 80–89 | 🟢 Gözləntiləri aşır |
| 70–79 | 🔵 Gözləntilərə cavab verir |
| 60–69 | 🟡 İnkişafa ehtiyac var |
| 0–59 | 🔴 Qeyri-qənaətbəxş |

</td>
<td valign="top">

**9-Box istedad matrisi** (potensial ↑ / performans →)

| | Aşağı | Orta | Yüksək |
|---|:-:|:-:|:-:|
| **Yüksək** | Kəşf edilməmiş istedad | Yüksək potensial | ⭐ Gələcəyin lideri |
| **Orta** | İnkişaf tələb edir | Əsas heyət | Yüksək performanslı mütəxəssis |
| **Aşağı** | Risk zonası | Sabit icraçı | Etibarlı ekspert |

</td>
</tr>
</table>

> **Nümunə:** KPI 87,5 · kompetensiya 80 · rəhbər 85 · özü 80 → 87,5×0,5 + 80×0,3 + 85×0,1 + 80×0,1 = **84,2 — “Gözləntiləri aşır”**

---

## 🖼️ Ekran görüntüləri

<table>
<tr>
<td width="50%"><b>Dashboard və addım-addım bələdçi</b><br><img src="docs/screenshots/dashboard.png" alt="Dashboard"></td>
<td width="50%"><b>Strateji hədəflər və kaskad xəritəsi</b><br><img src="docs/screenshots/strategy.png" alt="Kaskad"></td>
</tr>
<tr>
<td><b>Departament üzrə izləmə</b><br><img src="docs/screenshots/tracking.png" alt="Departament üzrə izləmə"></td>
<td><b>İşçi KPI-ları</b><br><img src="docs/screenshots/kpis.png" alt="KPI-lar"></td>
</tr>
<tr>
<td><b>Qiymətləndirmə</b><br><img src="docs/screenshots/evaluations.png" alt="Qiymətləndirmə"></td>
<td><b>Kalibrasiya və yekun təsdiq</b><br><img src="docs/screenshots/calibration.png" alt="Kalibrasiya"></td>
</tr>
<tr>
<td><b>AI analitika mərkəzi</b><br><img src="docs/screenshots/ai_insights.png" alt="AI Insights"></td>
<td><b>Hesabatlar (PDF / CSV)</b><br><img src="docs/screenshots/reports.png" alt="Hesabatlar"></td>
</tr>
</table>

---

## 🤖 AI modulları

| Modul | Nə edir |
|---|---|
| 📈 Performance Analyst | KPI, hədəf, kompetensiya və əvvəlki nəticələr əsasında 7 bölməli təhlil |
| 🔮 Predictive Analytics | Növbəti dövr üçün performans və risk proqnozu |
| 🌱 Development Advisor | Kompetensiya boşluqlarına görə fərdi inkişaf planı təklifi (HR təsdiqi ilə) |
| 🧠 Talent Intelligence | 9-Box və istedad təhlili |
| 📄 Report Generator | Hesabatlar üçün izahlı mətn |
| 💬 HR AI Assistant | Sistem məlumatları əsasında sualların cavablandırılması |

**İki iş rejimi:**

- 🟣 **Real AI** — `.env` faylında OpenAI API açarı və model göstərildikdə sorğular **OpenAI Responses API** vasitəsilə, strukturlaşdırılmış (JSON schema) cavabla işlənir.
- 🟡 **Demo AI Mode** — açar olmadıqda sistem **lokal, qaydalara əsaslanan mühərriklə** işləyir: nəticələr sistemdəki rəqəmlərdən (ballar, KPI nailiyyəti, kompetensiya boşluqları) qaydalar üzrə hazırlanır. Bu rejim **generativ AI deyil** və interfeysdə açıq şəkildə “Demo AI Mode” kimi göstərilir.

> 🔐 AI-a bütün Excel faylı göndərilmir — yalnız sual üçün lazım olan minimal və anonimləşdirilmiş məlumat. API açarı yalnız serverdə saxlanılır, brauzerə və log fayllarına düşmür.

---

## 🛠️ Texnologiyalar

| Qat | Texnologiya | Rolu |
|---|---|---|
| **Dil** | Python 3.10+ · HTML · CSS · JavaScript | Backend Python-da, interfeys HTML/CSS/JS ilə |
| **Backend** | Flask 3 | Veb server, marşrutlar, REST API, sessiya və rol əsaslı giriş |
| **Verilənlər bazası** | Excel (.xlsx) · pandas · openpyxl | 20 vərəqli iş kitabı; yaddaşda keş, atomik yazma, hər yazıdan əvvəl backup |
| **Frontend** | Jinja2 şablonları · Vanilla JS · Chart.js | Server tərəfdə render, qrafiklər; heç bir bal brauzerdə hesablanmır |
| **AI** | OpenAI Python SDK (Responses API) | Real AI rejimi; açar yoxdursa lokal qayda mühərriki |
| **Hesabatlar** | ReportLab (DejaVu şrifti) | Azərbaycan hərfləri ilə PDF hesabatlar, CSV ixracı |
| **Konfiqurasiya** | python-dotenv | Gizli parametrlər yalnız `.env` faylında |
| **İşə salma** | `run.bat` | Virtual mühit, asılılıqlar və serverin avtomatik qurulması (Windows) |

<sub>Kod həcmi: ~6 700 sətir Python · ~2 100 sətir HTML şablon · ~830 sətir CSS/JS</sub>

### Arxitektura

```mermaid
flowchart TB
    U[👤 Brauzer<br/>HTML · CSS · JS · Chart.js] -->|HTTP / JSON| F[⚙️ Flask app.py<br/>marşrutlar · sessiya · rollar]
    F --> S1[performance_service<br/>ballar · KPI · hədəflər]
    F --> S2[strategy_service<br/>kaskad · icra]
    F --> S3[workflow_service<br/>mərhələlər · kalibrasiya · 9-Box]
    F --> S4[analytics / report_service<br/>dashboard · PDF · CSV]
    F --> S5[ai_service<br/>Real AI / Demo AI]
    S1 & S2 & S3 & S4 --> DB[(📗 Excel DB<br/>performai_database.xlsx)]
    DB -.-> BK[(🗂️ backups/)]
    S5 -->|minimal, anonim məlumat| OA[☁️ OpenAI Responses API]
```

### Excel verilənlər bazası (20 vərəq)

`Employees` · `Departments` · `Positions` · `Users` · `Performance_Cycles` · `Goals` · `Goal_Library` · `KPI_Library` · `Employee_KPIs` · `Competencies` · `Competency_Requirements` · `Evaluations` · `Feedback` · `Calibration` · `Development_Plans` · `Talent_Reviews` · `AI_Insights` · `Workflow_History` · `Audit_Log` · `System_Meta`

Fayl ilk işə salınmada avtomatik yaradılır və 100 sintetik əməkdaşla doldurulur. Sonrakı yeniləmələr mövcud bazanı silmədən birdəfəlik miqrasiyalarla tətbiq olunur.

---

## 📁 Layihə strukturu

```text
PerformAI/
├── app.py                    # Flask tətbiqi: səhifələr və API
├── config.py                 # Parametrlər (.env-dən oxunur)
├── run.bat                   # Windows üçün bir kliklə işə salma
├── requirements.txt
├── .env.example              # Konfiqurasiya nümunəsi (açar olmadan)
├── services/
│   ├── excel_service.py      # Excel DB: sxem, keş, tranzaksiya, backup
│   ├── performance_service.py# Ballar, KPI, hədəflər, qiymətləndirmə
│   ├── strategy_service.py   # Strateji → departament → KPI kaskadı
│   ├── workflow_service.py   # Dövrlər, mərhələlər, kalibrasiya, 9-Box
│   ├── analytics_service.py  # Dashboard və təhlillər
│   ├── report_service.py     # PDF / CSV hesabatlar
│   ├── ai_service.py         # OpenAI Responses API + Demo AI
│   ├── employee_service.py   # Əməkdaşlar, rollar, görünürlük
│   └── demo_data.py …        # Sintetik demo məlumatları və miqrasiyalar
├── templates/                # Jinja2 HTML şablonları
├── static/                   # CSS, JS, Chart.js, şriftlər
├── database/                 # Excel bazası (gitə daxil edilmir)
└── docs/                     # README şəkilləri
```

---

## 🚀 Quraşdırma

**Tələb:** Windows 10/11 və [Python 3.10+](https://www.python.org/downloads/) (quraşdırmada “Add python.exe to PATH” seçin).

```bat
:: 1. Layihəni yükləyin və qovluğa keçin
git clone https://github.com/<istifadeci-adi>/PerformAI.git
cd PerformAI

:: 2. İşə salın — virtual mühit və asılılıqlar avtomatik qurulur
run.bat
```

Brauzerdə **http://127.0.0.1:5000** açılır.

<details>
<summary><b>Əl ilə quraşdırma (istənilən OS)</b></summary>

```bash
python -m venv venv
venv\Scripts\activate          # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
copy .env.example .env         # Linux/macOS: cp .env.example .env
python app.py
```
</details>

<details>
<summary><b>Real AI rejimini qoşmaq</b></summary>

`.env` faylında:

```ini
OPENAI_API_KEY=sizin_açarınız
OPENAI_MODEL=istifadə_etdiyiniz_model
```

Açar göstərilməsə, sistem avtomatik **Demo AI Mode**-da işləyir. `.env` faylı `.gitignore`-dadır və heç vaxt repozitoriyaya yüklənməməlidir.
</details>

### 🔑 Demo hesablar

| Rol | İstifadəçi adı | Şifrə | Nə görür |
|---|---|---|---|
| HR Admin | `hradmin` | `Admin123!` | Hər şey: bütün əməkdaşlar, kalibrasiya, AI, hesabatlar, sistem |
| Rəhbər | `manager` | `Manager123!` | Öz komandası, hədəf təsdiqi, rəhbər qiymətləndirməsi |
| Əməkdaş | `employee` | `Employee123!` | Yalnız öz hədəfləri, KPI-ları və qiymətləndirməsi |

> ⚠️ Bunlar yalnız lokal demo üçün nəzərdə tutulmuş şifrələrdir. Real istifadədən əvvəl dəyişdirilməlidir.

---

## 🔐 Təhlükəsizlik prinsipləri

- ✅ Bütün hesablamalar serverdə aparılır, brauzerdə bal dəyişdirilə bilməz
- ✅ Rol əsaslı giriş: HR Admin · Rəhbər · Əməkdaş
- ✅ Hər dəyişiklik `Audit_Log`, hər mərhələ keçidi `Workflow_History` vərəqinə yazılır
- ✅ Hər yazıdan əvvəl avtomatik backup, eyni vaxtda yazmaların qarşısı alınır
- ✅ API açarı yalnız `.env`-də, frontend və loglarda görünmür
- ✅ Demo bazadakı bütün əməkdaşlar **sintetikdir** — real şəxslərin məlumatı istifadə olunmur

---

## 🧭 Hazırda sistemdə olmayanlar

- 360° qiymətləndirmə (həmkar və tabelikdə olanların rəyi) — sistem 180° modeldədir
- Çoxistifadəçili server bazası — demo versiya Excel faylı ilə lokal işləyir

---

<div align="center">

**PerformAI** · AI əsaslı Performans İdarəetmə Sistemi · Demo versiya

<sub>Bütün əməkdaş məlumatları süni yaradılıb. AI tövsiyə verir — qərar insanındır.</sub>

</div>

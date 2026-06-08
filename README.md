# Libyan-Community-Form
[libyan_community_form.html](https://github.com/user-attachments/files/28717441/libyan_community_form.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>استمارة عضوية الجالية الليبية – لندن، أونتاريو</title>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@300;400;600;700&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --green: #1a6b3c;
      --green-light: #2a8a50;
      --green-pale: #e8f5ee;
      --red: #c0392b;
      --black: #111;
      --sand: #f5f0e8;
      --sand-dark: #ede5d4;
      --white: #fff;
      --text: #1a1a1a;
      --muted: #666;
      --border: #ccc;
      --radius: 8px;
      --shadow: 0 2px 16px rgba(0,0,0,0.08);
    }

    body {
      font-family: 'Cairo', sans-serif;
      background: var(--sand);
      color: var(--text);
      min-height: 100vh;
      padding: 0;
    }

    /* HEADER */
    .header {
      background: linear-gradient(135deg, var(--green) 0%, #0d4a28 100%);
      color: var(--white);
      padding: 40px 24px 32px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }
    .header::before {
      content: '';
      position: absolute;
      inset: 0;
      background-image: repeating-linear-gradient(
        45deg, transparent, transparent 20px,
        rgba(255,255,255,0.03) 20px, rgba(255,255,255,0.03) 40px
      );
    }
    .header-flag {
      display: flex;
      justify-content: center;
      gap: 0;
      margin-bottom: 18px;
      position: relative;
      z-index: 1;
    }
    .flag-stripe {
      width: 60px;
      height: 8px;
      border-radius: 4px;
    }
    .flag-stripe.red { background: #ef4135; }
    .flag-stripe.black { background: #111; margin: 0 2px; }
    .flag-stripe.green { background: #23a355; }

    .header-title-ar {
      font-family: 'Amiri', serif;
      font-size: clamp(1.4rem, 4vw, 2rem);
      font-weight: 700;
      letter-spacing: 0.02em;
      line-height: 1.4;
      position: relative;
      z-index: 1;
      margin-bottom: 6px;
    }
    .header-title-en {
      font-family: 'Cairo', sans-serif;
      font-size: clamp(0.85rem, 2vw, 1rem);
      font-weight: 300;
      opacity: 0.85;
      letter-spacing: 0.05em;
      position: relative;
      z-index: 1;
      direction: ltr;
    }
    .header-divider {
      width: 60px;
      height: 2px;
      background: rgba(255,255,255,0.4);
      margin: 16px auto;
      position: relative;
      z-index: 1;
    }

    /* INTRO BOX */
    .intro-box {
      background: var(--white);
      border-right: 4px solid var(--green);
      padding: 24px;
      margin: 24px auto;
      max-width: 780px;
      border-radius: 0 var(--radius) var(--radius) 0;
      box-shadow: var(--shadow);
    }
    .intro-box h3 {
      color: var(--green);
      font-size: 1rem;
      font-weight: 700;
      margin-bottom: 12px;
    }
    .intro-box ul {
      padding-right: 20px;
      color: var(--text);
      font-size: 0.9rem;
      line-height: 1.9;
    }
    .notice {
      background: #fff8e1;
      border: 1px solid #ffe082;
      border-radius: var(--radius);
      padding: 14px 18px;
      font-size: 0.88rem;
      color: #5a4400;
      margin-top: 14px;
    }
    .notice strong { color: #c67c00; }

    /* FORM WRAPPER */
    .form-wrapper {
      max-width: 780px;
      margin: 0 auto 60px;
      padding: 0 16px;
    }

    /* SECTION */
    .section {
      background: var(--white);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      margin-bottom: 24px;
      overflow: hidden;
      animation: fadeUp 0.4s ease both;
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(12px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    .section:nth-child(1) { animation-delay: 0.05s; }
    .section:nth-child(2) { animation-delay: 0.1s; }
    .section:nth-child(3) { animation-delay: 0.15s; }
    .section:nth-child(4) { animation-delay: 0.2s; }
    .section:nth-child(5) { animation-delay: 0.25s; }

    .section-header {
      background: var(--green);
      color: var(--white);
      padding: 14px 22px;
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .section-header .num {
      background: rgba(255,255,255,0.25);
      border-radius: 50%;
      width: 30px;
      height: 30px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.85rem;
      font-weight: 700;
      flex-shrink: 0;
    }
    .section-header h2 {
      font-size: 1rem;
      font-weight: 700;
      font-family: 'Amiri', serif;
      letter-spacing: 0.02em;
    }

    .section-body { padding: 22px; }

    /* FIELD */
    .field {
      margin-bottom: 22px;
    }
    .field:last-child { margin-bottom: 0; }

    label.field-label {
      display: block;
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--text);
      margin-bottom: 8px;
    }
    label.field-label .req {
      color: var(--red);
      margin-right: 3px;
      font-size: 1rem;
    }
    label.field-label .opt {
      font-weight: 300;
      color: var(--muted);
      font-size: 0.8rem;
      margin-right: 5px;
    }

    input[type="text"],
    input[type="email"],
    input[type="tel"],
    input[type="number"] {
      width: 100%;
      border: 1.5px solid var(--border);
      border-radius: 6px;
      padding: 10px 14px;
      font-size: 0.93rem;
      font-family: 'Cairo', sans-serif;
      color: var(--text);
      background: var(--sand);
      transition: border-color 0.2s, box-shadow 0.2s;
      direction: rtl;
    }
    input[type="number"] {
      max-width: 120px;
    }
    input:focus {
      outline: none;
      border-color: var(--green);
      box-shadow: 0 0 0 3px rgba(26,107,60,0.12);
      background: var(--white);
    }

    /* RADIO / CHECKBOX */
    .options-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 4px;
    }
    .opt-pill {
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--sand);
      border: 1.5px solid var(--border);
      border-radius: 6px;
      padding: 8px 14px;
      cursor: pointer;
      font-size: 0.88rem;
      transition: all 0.18s;
      user-select: none;
    }
    .opt-pill:hover {
      border-color: var(--green-light);
      background: var(--green-pale);
    }
    .opt-pill input { display: none; }
    .opt-pill .circle {
      width: 16px;
      height: 16px;
      border-radius: 50%;
      border: 2px solid var(--border);
      flex-shrink: 0;
      transition: all 0.18s;
      position: relative;
    }
    .opt-pill input[type="radio"]:checked ~ .circle,
    .opt-pill input[type="checkbox"]:checked ~ .circle {
      border-color: var(--green);
      background: var(--green);
    }
    .opt-pill input[type="radio"]:checked ~ .circle::after,
    .opt-pill input[type="checkbox"]:checked ~ .circle::after {
      content: '';
      position: absolute;
      inset: 3px;
      border-radius: 50%;
      background: white;
    }
    .opt-pill input[type="checkbox"] ~ .circle { border-radius: 4px; }
    .opt-pill input[type="checkbox"]:checked ~ .circle::after {
      border-radius: 1px;
      inset: 2px;
      background: transparent;
      border: 2px solid white;
      border-top: none;
      border-right: none;
      transform: rotate(-45deg);
      border-radius: 0;
      top: 3px; left: 2px;
      width: 9px; height: 5px;
      inset: unset;
    }
    .opt-pill.selected {
      border-color: var(--green);
      background: var(--green-pale);
      color: var(--green);
      font-weight: 600;
    }

    /* AGE TABLE */
    .age-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
    }
    .age-table th {
      background: var(--green-pale);
      color: var(--green);
      padding: 10px 14px;
      text-align: right;
      font-weight: 700;
      border-bottom: 2px solid var(--green);
    }
    .age-table td {
      padding: 10px 14px;
      border-bottom: 1px solid #eee;
      vertical-align: middle;
    }
    .age-table tr:last-child td { border-bottom: none; }
    .age-table tr:hover td { background: var(--sand); }
    .age-table input[type="number"] {
      max-width: 80px;
      padding: 7px 10px;
      text-align: center;
    }

    /* AGREE ROW */
    .agree-row {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      background: var(--green-pale);
      border: 1.5px solid var(--green);
      border-radius: 8px;
      padding: 16px;
      cursor: pointer;
    }
    .agree-row input[type="checkbox"] {
      width: 20px;
      height: 20px;
      accent-color: var(--green);
      flex-shrink: 0;
      margin-top: 2px;
    }
    .agree-text { font-size: 0.88rem; line-height: 1.7; }
    .agree-text strong { color: var(--green); }

    /* DATE ROW */
    .date-row {
      display: flex;
      align-items: center;
      gap: 8px;
      direction: ltr;
      flex-wrap: wrap;
    }
    .date-row input {
      width: 70px;
      text-align: center;
      direction: ltr;
    }
    .date-sep {
      font-size: 1.2rem;
      color: var(--muted);
      font-weight: 700;
    }
    .date-label {
      font-size: 0.8rem;
      color: var(--muted);
      display: block;
      text-align: center;
      margin-top: 3px;
    }

    /* SUBMIT */
    .submit-section {
      text-align: center;
      padding: 8px 0 24px;
    }
    .btn-submit {
      background: linear-gradient(135deg, var(--green), #0d4a28);
      color: white;
      border: none;
      padding: 16px 60px;
      font-size: 1.05rem;
      font-family: 'Cairo', sans-serif;
      font-weight: 700;
      border-radius: 50px;
      cursor: pointer;
      letter-spacing: 0.03em;
      box-shadow: 0 4px 20px rgba(26,107,60,0.35);
      transition: transform 0.15s, box-shadow 0.15s;
    }
    .btn-submit:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 28px rgba(26,107,60,0.45);
    }
    .btn-submit:active { transform: translateY(0); }

    /* SUCCESS */
    .success-msg {
      display: none;
      background: var(--green-pale);
      border: 2px solid var(--green);
      border-radius: var(--radius);
      padding: 30px;
      text-align: center;
      margin-top: 20px;
    }
    .success-msg h3 {
      color: var(--green);
      font-size: 1.3rem;
      font-family: 'Amiri', serif;
      margin-bottom: 8px;
    }
    .success-msg p { color: var(--muted); font-size: 0.9rem; }

    /* FOOTER */
    .footer {
      text-align: center;
      padding: 20px;
      color: var(--muted);
      font-size: 0.8rem;
      border-top: 1px solid var(--sand-dark);
    }

    @media (max-width: 540px) {
      .section-body { padding: 16px; }
      .age-table th, .age-table td { padding: 8px 10px; }
      .btn-submit { padding: 14px 36px; font-size: 0.97rem; }
    }
  </style>
</head>
<body>

<!-- HEADER -->
<div class="header">
  <div class="header-flag">
    <div class="flag-stripe red"></div>
    <div class="flag-stripe black"></div>
    <div class="flag-stripe green"></div>
  </div>
  <div class="header-title-ar">استمارة عضوية الجالية الليبية</div>
  <div class="header-title-ar" style="font-size:1.1rem; opacity:0.9">لندن – أونتاريو</div>
  <div class="header-divider"></div>
  <div class="header-title-en">Libyan Community Association of London, Ontario</div>
  <div class="header-title-en" style="margin-top:4px; opacity:0.7">Membership Registration Form</div>
</div>

<!-- INTRO -->
<div class="intro-box" style="max-width:780px; margin:24px auto;">
  <h3>🌿 أهداف هذه الاستمارة</h3>
  <ul>
    <li>إنشاء قاعدة بيانات دقيقة لأفراد الجالية</li>
    <li>تسهيل التواصل مع أعضاء الجالية</li>
    <li>دعم التخطيط للأنشطة والبرامج الاجتماعية والثقافية والتعليمية</li>
    <li>إصدار بطاقات العضوية الإلكترونية</li>
    <li>إعداد إحصائيات تساعد الجالية في خدمة أفرادها بشكل أفضل</li>
  </ul>
  <div class="notice">
    <strong>ملاحظة هامة:</strong> حرصاً على خصوصية الأسر، لا تطلب هذه الاستمارة أسماء أفراد الأسرة الآخرين،
    ويتم الاكتفاء باسم رب الأسرة والإحصائيات العامة لأفراد الأسرة.
  </div>
</div>

<!-- FORM -->
<div class="form-wrapper">
<form id="mainForm" onsubmit="handleSubmit(event)" novalidate>

  <!-- SECTION 1 -->
  <div class="section">
    <div class="section-header">
      <div class="num">١</div>
      <h2>القسم الأول: معلومات رب الأسرة</h2>
    </div>
    <div class="section-body">

      <div class="field">
        <label class="field-label" for="fullName"><span class="req">*</span> الاسم الكامل لرب الأسرة</label>
        <input type="text" id="fullName" name="fullName" placeholder="أدخل الاسم الكامل" required />
      </div>

      <div class="field">
        <label class="field-label" for="phone"><span class="req">*</span> رقم الهاتف الرئيسي</label>
        <input type="tel" id="phone" name="phone" placeholder="مثال: 519-000-0000" required />
      </div>

      <div class="field">
        <label class="field-label" for="email"><span class="req">*</span> البريد الإلكتروني</label>
        <input type="email" id="email" name="email" placeholder="example@email.com" dir="ltr" required />
      </div>

      <div class="field">
        <label class="field-label" for="address"> عنوان السكن <span class="opt">(اختياري)</span></label>
        <input type="text" id="address" name="address" placeholder="رقم المنزل، الشارع" />
      </div>

      <div class="field">
        <label class="field-label"><span class="req">*</span> المدينة الحالية</label>
        <div class="options-grid" id="cityGroup">
          <label class="opt-pill">
            <input type="radio" name="city" value="London" required />
            <span class="circle"></span> London
          </label>
          <label class="opt-pill">
            <input type="radio" name="city" value="St. Thomas" />
            <span class="circle"></span> St. Thomas
          </label>
          <label class="opt-pill">
            <input type="radio" name="city" value="Woodstock" />
            <span class="circle"></span> Woodstock
          </label>
          <label class="opt-pill">
            <input type="radio" name="city" value="Strathroy" />
            <span class="circle"></span> Strathroy
          </label>
          <label class="opt-pill">
            <input type="radio" name="city" value="Dorchester" />
            <span class="circle"></span> Dorchester
          </label>
          <label class="opt-pill">
            <input type="radio" name="city" value="Komoka" />
            <span class="circle"></span> Komoka
          </label>
          <label class="opt-pill">
            <input type="radio" name="city" value="أخرى" />
            <span class="circle"></span> أخرى
          </label>
        </div>
      </div>

      <div class="field">
        <label class="field-label" for="postal"> الرمز البريدي <span class="opt">(اختياري)</span></label>
        <input type="text" id="postal" name="postal" placeholder="مثال: N6A 1A1" dir="ltr" style="max-width:160px"/>
      </div>

      <div class="field">
        <label class="field-label"><span class="req">*</span> الحالة الاجتماعية</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="radio" name="marital" value="متزوج" required /><span class="circle"></span> متزوج</label>
          <label class="opt-pill"><input type="radio" name="marital" value="أعزب" /><span class="circle"></span> أعزب</label>
          <label class="opt-pill"><input type="radio" name="marital" value="مطلق" /><span class="circle"></span> مطلق</label>
          <label class="opt-pill"><input type="radio" name="marital" value="أرمل" /><span class="circle"></span> أرمل</label>
        </div>
      </div>

      <div class="field">
        <label class="field-label"><span class="req">*</span> الجنسية الحالية</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="radio" name="nationality" value="كندية" required /><span class="circle"></span> كندية</label>
          <label class="opt-pill"><input type="radio" name="nationality" value="ليبية" /><span class="circle"></span> ليبية</label>
          <label class="opt-pill"><input type="radio" name="nationality" value="كندية وليبية" /><span class="circle"></span> كندية وليبية</label>
          <label class="opt-pill"><input type="radio" name="nationality" value="أخرى" /><span class="circle"></span> أخرى</label>
        </div>
      </div>

      <div class="field">
        <label class="field-label"><span class="req">*</span> وضع الإقامة في كندا</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="radio" name="residency" value="مواطن كندي" required /><span class="circle"></span> مواطن كندي</label>
          <label class="opt-pill"><input type="radio" name="residency" value="مقيم دائم" /><span class="circle"></span> مقيم دائم</label>
          <label class="opt-pill"><input type="radio" name="residency" value="تصريح عمل" /><span class="circle"></span> تصريح عمل</label>
          <label class="opt-pill"><input type="radio" name="residency" value="تصريح دراسة" /><span class="circle"></span> تصريح دراسة</label>
          <label class="opt-pill"><input type="radio" name="residency" value="زائر" /><span class="circle"></span> زائر</label>
          <label class="opt-pill"><input type="radio" name="residency" value="أخرى" /><span class="circle"></span> أخرى</label>
        </div>
      </div>

    </div>
  </div>

  <!-- SECTION 2 -->
  <div class="section">
    <div class="section-header">
      <div class="num">٢</div>
      <h2>القسم الثاني: إحصائية أفراد الأسرة</h2>
    </div>
    <div class="section-body">

      <table class="age-table">
        <thead>
          <tr>
            <th>الفئة العمرية</th>
            <th style="text-align:center">ذكور</th>
            <th style="text-align:center">إناث</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>0 – 5 سنوات</td>
            <td><input type="number" name="m_0_5" min="0" value="0" /></td>
            <td><input type="number" name="f_0_5" min="0" value="0" /></td>
          </tr>
          <tr>
            <td>6 – 13 سنة</td>
            <td><input type="number" name="m_6_13" min="0" value="0" /></td>
            <td><input type="number" name="f_6_13" min="0" value="0" /></td>
          </tr>
          <tr>
            <td>14 – 17 سنة</td>
            <td><input type="number" name="m_14_17" min="0" value="0" /></td>
            <td><input type="number" name="f_14_17" min="0" value="0" /></td>
          </tr>
          <tr>
            <td>18 – 24 سنة</td>
            <td><input type="number" name="m_18_24" min="0" value="0" /></td>
            <td><input type="number" name="f_18_24" min="0" value="0" /></td>
          </tr>
          <tr>
            <td>25 – 39 سنة</td>
            <td><input type="number" name="m_25_39" min="0" value="0" /></td>
            <td><input type="number" name="f_25_39" min="0" value="0" /></td>
          </tr>
          <tr>
            <td>40 – 59 سنة</td>
            <td><input type="number" name="m_40_59" min="0" value="0" /></td>
            <td><input type="number" name="f_40_59" min="0" value="0" /></td>
          </tr>
          <tr>
            <td>60 سنة فأكثر</td>
            <td><input type="number" name="m_60p" min="0" value="0" /></td>
            <td><input type="number" name="f_60p" min="0" value="0" /></td>
          </tr>
        </tbody>
      </table>

    </div>
  </div>

  <!-- SECTION 3 -->
  <div class="section">
    <div class="section-header">
      <div class="num">٣</div>
      <h2>القسم الثالث: معلومات العضوية</h2>
    </div>
    <div class="section-body">

      <div class="field">
        <label class="field-label" for="totalFamily"><span class="req">*</span> العدد الإجمالي لأفراد الأسرة</label>
        <input type="number" id="totalFamily" name="totalFamily" min="1" placeholder="0" required />
      </div>

      <div class="field">
        <label class="field-label"><span class="req">*</span> هل ترغب في الحصول على بطاقة عضوية إلكترونية؟</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="radio" name="memberCard" value="نعم" required /><span class="circle"></span> نعم</label>
          <label class="opt-pill"><input type="radio" name="memberCard" value="لا" /><span class="circle"></span> لا</label>
        </div>
      </div>

      <div class="field">
        <label class="field-label"><span class="req">*</span> هل توافق على تلقي رسائل الجالية والإعلانات؟</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="radio" name="receiveNews" value="نعم" required /><span class="circle"></span> نعم</label>
          <label class="opt-pill"><input type="radio" name="receiveNews" value="لا" /><span class="circle"></span> لا</label>
        </div>
      </div>

      <div class="field">
        <label class="field-label">هل لديك الرغبة في التطوع للمساعدة في أنشطة الجالية؟</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="radio" name="volunteer" value="نعم" /><span class="circle"></span> نعم</label>
          <label class="opt-pill"><input type="radio" name="volunteer" value="لا" /><span class="circle"></span> لا</label>
        </div>
      </div>

      <div class="field">
        <label class="field-label">المجالات التي يمكن أن تساهم بها <span class="opt">(اختياري)</span></label>
        <div class="options-grid">
          <label class="opt-pill"><input type="checkbox" name="contrib" value="تنظيم الفعاليات" /><span class="circle"></span> تنظيم الفعاليات</label>
          <label class="opt-pill"><input type="checkbox" name="contrib" value="الأنشطة الشبابية" /><span class="circle"></span> الأنشطة الشبابية</label>
          <label class="opt-pill"><input type="checkbox" name="contrib" value="الأنشطة النسائية" /><span class="circle"></span> الأنشطة النسائية</label>
          <label class="opt-pill"><input type="checkbox" name="contrib" value="الأنشطة الرياضية" /><span class="circle"></span> الأنشطة الرياضية</label>
          <label class="opt-pill"><input type="checkbox" name="contrib" value="التعليم والدروس" /><span class="circle"></span> التعليم والدروس</label>
          <label class="opt-pill"><input type="checkbox" name="contrib" value="الإعلام والتواصل" /><span class="circle"></span> الإعلام والتواصل</label>
          <label class="opt-pill"><input type="checkbox" name="contrib" value="الدعم اللوجستي" /><span class="circle"></span> الدعم اللوجستي</label>
          <label class="opt-pill"><input type="checkbox" name="contrib" value="أخرى" /><span class="circle"></span> أخرى</label>
        </div>
      </div>

    </div>
  </div>

  <!-- SECTION 4 -->
  <div class="section">
    <div class="section-header">
      <div class="num">٤</div>
      <h2>القسم الرابع: معلومات اختيارية للتخطيط</h2>
    </div>
    <div class="section-body">

      <div class="field">
        <label class="field-label">هل يوجد طلاب جامعيون أو طلاب كليات داخل الأسرة؟</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="radio" name="students" value="نعم" /><span class="circle"></span> نعم</label>
          <label class="opt-pill"><input type="radio" name="students" value="لا" /><span class="circle"></span> لا</label>
        </div>
      </div>

      <div class="field">
        <label class="field-label">هل يوجد كبار سن (65 سنة فأكثر) داخل الأسرة؟</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="radio" name="elderly" value="نعم" /><span class="circle"></span> نعم</label>
          <label class="opt-pill"><input type="radio" name="elderly" value="لا" /><span class="circle"></span> لا</label>
        </div>
      </div>

      <div class="field">
        <label class="field-label">هل يوجد أطفال أقل من 12 سنة داخل الأسرة؟</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="radio" name="children" value="نعم" /><span class="circle"></span> نعم</label>
          <label class="opt-pill"><input type="radio" name="children" value="لا" /><span class="circle"></span> لا</label>
        </div>
      </div>

      <div class="field">
        <label class="field-label">هل تفضل تلقي أخبار الجالية عبر:</label>
        <div class="options-grid">
          <label class="opt-pill"><input type="checkbox" name="channel" value="البريد الإلكتروني" /><span class="circle"></span> البريد الإلكتروني</label>
          <label class="opt-pill"><input type="checkbox" name="channel" value="الرسائل النصية" /><span class="circle"></span> الرسائل النصية</label>
          <label class="opt-pill"><input type="checkbox" name="channel" value="واتساب" /><span class="circle"></span> واتساب</label>
          <label class="opt-pill"><input type="checkbox" name="channel" value="فيسبوك" /><span class="circle"></span> فيسبوك</label>
          <label class="opt-pill"><input type="checkbox" name="channel" value="جميع ما سبق" /><span class="circle"></span> جميع ما سبق</label>
        </div>
      </div>

    </div>
  </div>

  <!-- SECTION 5 -->
  <div class="section">
    <div class="section-header">
      <div class="num">٥</div>
      <h2>القسم الخامس: الإقرار والموافقة</h2>
    </div>
    <div class="section-body">

      <p style="font-size:0.88rem; line-height:1.8; color:var(--text); margin-bottom:18px">
        أقر بأن جميع المعلومات الواردة في هذه الاستمارة صحيحة حسب علمي. وأوافق على استخدام هذه المعلومات لأغراض:
        إدارة عضوية الجالية، وإعداد الإحصائيات العامة، والتواصل مع أعضاء الجالية، وتنظيم الأنشطة والبرامج والخدمات.
        كما أقر بأن الجالية ستتعامل مع هذه المعلومات بسرية تامة ولن يتم نشرها أو مشاركتها مع أي جهة خارجية
        إلا بموافقتي أو وفق ما يقتضيه القانون الكندي.
      </p>

      <div class="field">
        <label class="agree-row" id="agreeRow">
          <input type="checkbox" id="agreeCheck" name="agree" required />
          <div class="agree-text">
            <strong>✓ أوافق على ما ورد أعلاه</strong><br/>
            I agree to the above terms and confirm the accuracy of my information.
          </div>
        </label>
      </div>

      <div class="field">
        <label class="field-label" for="sigName"><span class="req">*</span> الاسم الكامل (التوقيع)</label>
        <input type="text" id="sigName" name="sigName" placeholder="أدخل اسمك الكامل للتأكيد" required />
      </div>

      <div class="field">
        <label class="field-label">التاريخ</label>
        <div class="date-row">
          <div>
            <input type="text" name="dateDay" id="dateDay" placeholder="DD" maxlength="2" />
            <span class="date-label">يوم</span>
          </div>
          <span class="date-sep">/</span>
          <div>
            <input type="text" name="dateMonth" id="dateMonth" placeholder="MM" maxlength="2" />
            <span class="date-label">شهر</span>
          </div>
          <span class="date-sep">/</span>
          <div>
            <input type="text" name="dateYear" id="dateYear" placeholder="YYYY" maxlength="4" style="width:90px"/>
            <span class="date-label">سنة</span>
          </div>
        </div>
      </div>

    </div>
  </div>

  <div class="submit-section">
    <button type="submit" class="btn-submit">إرسال الاستمارة &nbsp; ✓</button>
  </div>

  <div class="success-msg" id="successMsg">
    <h3>🎉 شكراً لك! تم استلام استمارتك بنجاح.</h3>
    <p>سيتواصل معك فريق الجالية الليبية في لندن – أونتاريو قريباً.</p>
    <p style="margin-top:8px; direction:ltr">Thank you! Your membership form has been successfully submitted.</p>
  </div>

</form>
</div>

<div class="footer">
  الجالية الليبية في لندن – أونتاريو &nbsp;|&nbsp; Libyan Community Association of London, Ontario
</div>

<script>
  // Highlight selected pills
  document.querySelectorAll('.opt-pill input').forEach(input => {
    input.addEventListener('change', () => {
      if (input.type === 'radio') {
        document.querySelectorAll(`input[name="${input.name}"]`).forEach(r => {
          r.closest('.opt-pill').classList.remove('selected');
        });
      }
      if (input.checked) input.closest('.opt-pill').classList.add('selected');
      else input.closest('.opt-pill').classList.remove('selected');
    });
  });

  // Auto-fill today's date
  const today = new Date();
  document.getElementById('dateDay').value = String(today.getDate()).padStart(2,'0');
  document.getElementById('dateMonth').value = String(today.getMonth()+1).padStart(2,'0');
  document.getElementById('dateYear').value = today.getFullYear();

  function handleSubmit(e) {
    e.preventDefault();
    const form = document.getElementById('mainForm');
    if (!form.checkValidity()) {
      form.reportValidity();
      return;
    }
    if (!document.getElementById('agreeCheck').checked) {
      alert('يرجى الموافقة على الإقرار قبل الإرسال.');
      return;
    }
    // Here you would send form data to your backend / Google Sheets / etc.
    form.style.display = 'none';
    const msg = document.getElementById('successMsg');
    msg.style.display = 'block';
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
</script>
</body>
</html>

mkdir -p docs && cat > docs/form.html <<'HTML'
<!doctype html>
<html>
  <body>
    <form action="https://formspree.io/f/{your_formspree_id}" method="POST">
      <label>Name: <input type="text" name="name" required></label>
      <label>Email: <input type="email" name="_replyto" required></label>
      <label>Message: <textarea name="message" required></textarea></label>
      <input type="hidden" name="_subject" value="New form submission">
      <button type="submit">Send</button>
    </form>
  </body>
</html>
HTML
git add docs/form.html && git commit -m "Add public form" && git push
$BROWSER https://formspree.io/
$BROWSER https://github.com/saifessanussi/Libyan-Community-/settings/pages

<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CV - Nguyễn Huỳnh Yến Nhi | Trợ giảng Toán – Tiếng Việt cấp 1</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Quicksand', sans-serif;
    }

    html {
      -webkit-text-size-adjust: 100%;
      overflow-x: hidden;
    }

    body {
      background-color: #f3f5f8;
      color: #2b3440;
      display: flex;
      justify-content: center;
      padding: 36px 16px;
      line-height: 1.6;
      min-height: 100vh;
      overflow-x: hidden;
    }

    .cv-container {
      width: 100%;
      max-width: 920px;
      background-color: #ffffff;
      border-radius: 14px;
      box-shadow: 0 10px 28px rgba(27, 46, 75, 0.08);
      display: flex;
      overflow: hidden;
      border: 1px solid #e1e7ef;
    }

    /* CỘT BÊN TRÁI */
    .left-column {
      width: 35%;
      background-color: #eef3f8;
      padding: 36px 26px;
      color: #2b3440;
      border-right: 1px solid #dce4ee;
    }

    .avatar-box {
      width: 118px;
      height: 118px;
      border-radius: 12px;
      overflow: hidden;
      border: 3px solid #ffffff;
      box-shadow: 0 4px 12px rgba(27, 46, 75, 0.12);
      background-color: #dfe7f0;
      margin-bottom: 24px;
    }

    .avatar-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .left-section {
      margin-bottom: 24px;
    }

    .left-section:last-child {
      margin-bottom: 0;
    }

    .left-title {
      font-size: 13px;
      font-weight: 700;
      color: #1f3a5f;
      text-transform: uppercase;
      letter-spacing: 0.7px;
      margin-bottom: 11px;
      padding-bottom: 5px;
      border-bottom: 2px solid #c5d3e3;
    }

    .zalo-highlight {
      display: inline-block;
      background-color: #1f3a5f;
      color: #ffffff;
      font-size: 13px;
      font-weight: 700;
      padding: 6px 12px;
      border-radius: 8px;
      margin-bottom: 12px;
      letter-spacing: 0.2px;
    }

    .contact-list {
      list-style: none;
      font-size: 13px;
      font-weight: 500;
      color: #334155;
    }

    .contact-list li {
      margin-bottom: 8px;
      word-break: break-word;
    }

    .contact-list li:last-child {
      margin-bottom: 0;
    }

    .info-list {
      list-style: none;
      font-size: 13px;
      font-weight: 500;
      color: #334155;
    }

    .info-list li {
      position: relative;
      padding-left: 14px;
      margin-bottom: 8px;
    }

    .info-list li::before {
      content: "•";
      position: absolute;
      left: 0;
      color: #1f3a5f;
      font-weight: 700;
    }

    .info-list li:last-child {
      margin-bottom: 0;
    }

    .sub-group-title {
      font-size: 13px;
      font-weight: 700;
      color: #1f3a5f;
      margin-top: 10px;
      margin-bottom: 6px;
    }

    /* CỘT BÊN PHẢI */
    .right-column {
      width: 65%;
      padding: 38px 36px;
      background-color: #ffffff;
    }

    .header-block {
      padding-bottom: 18px;
      border-bottom: 2px solid #e6ecf3;
      margin-bottom: 24px;
    }

    .header-name {
      font-size: 26px;
      font-weight: 700;
      color: #182c47;
      letter-spacing: 0.3px;
    }

    .header-role {
      display: inline-block;
      margin-top: 6px;
      margin-bottom: 10px;
      font-size: 13.5px;
      font-weight: 700;
      color: #264e86;
      background-color: #eef4fb;
      padding: 4px 12px;
      border-radius: 6px;
      border-left: 3px solid #264e86;
    }

    .header-education {
      font-size: 13px;
      font-weight: 700;
      color: #1f3a5f;
      margin-bottom: 8px;
    }

    .header-intro {
      font-size: 13.5px;
      font-weight: 500;
      color: #3d4b5c;
    }

    .right-section {
      margin-bottom: 24px;
    }

    .right-section:last-child {
      margin-bottom: 0;
    }

    .right-title {
      font-size: 14px;
      font-weight: 700;
      color: #182c47;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      margin-bottom: 12px;
      padding-bottom: 5px;
      border-bottom: 1.5px solid #e6ecf3;
    }

    .detail-list {
      list-style: none;
      font-size: 13.5px;
      font-weight: 500;
      color: #334155;
    }

    .detail-list li {
      position: relative;
      padding-left: 16px;
      margin-bottom: 9px;
    }

    .detail-list li::before {
      content: "•";
      position: absolute;
      left: 0;
      color: #264e86;
      font-weight: 700;
    }

    .detail-list li:last-child {
      margin-bottom: 0;
    }

    @media (max-width: 720px) {
      body {
        padding: 14px 10px;
      }
      .cv-container {
        flex-direction: column;
        border-radius: 12px;
      }
      .left-column,
      .right-column {
        width: 100%;
        border-right: none;
      }
      .left-column {
        padding: 26px 20px;
        border-bottom: 1px solid #dce4ee;
      }
      .right-column {
        padding: 26px 20px;
      }
      .avatar-box {
        margin: 0 auto 20px auto;
      }
      .header-name {
        font-size: 22px;
      }
    }

    @media print {
      body {
        background-color: #ffffff;
        padding: 0;
      }
      .cv-container {
        box-shadow: none;
        border: none;
        max-width: 100%;
      }
    }
  </style>
</head>
<body>

  <div class="cv-container">
    <!-- CỘT TRÁI -->
    <aside class="left-column">
      <div class="avatar-box">
        <img src="MEITU_20260621_204322089.jpeg" alt="Ảnh đại diện Nguyễn Huỳnh Yến Nhi">
      </div>

      <div class="left-section">
        <h2 class="left-title">Liên hệ</h2>
        <ul class="contact-list">
          <li>SĐT/Zalo: 0375361308</li>
          <li>Email: yeensnhi0111@gmail.com</li>
          <li>Địa chỉ: Xã Tân Vĩnh Lộc, TPHCM</li>
        </ul>
      </div>

      <div class="left-section">
        <h2 class="left-title">Hình thức &amp; Phạm vi hỗ trợ</h2>
        <ul class="info-list">
          <li>Hỗ trợ trực tiếp tại lớp / trung tâm / nhóm nhỏ</li>
          <li>Kèm bài, dò vở, hướng dẫn từng bước theo nhịp của từng bé</li>
        </ul>

        <p class="sub-group-title">Học sinh lớp 1 – 5:</p>
        <ul class="info-list">
          <li>Củng cố kiến thức Toán &amp; Tiếng Việt cơ bản</li>
          <li>Rèn thói quen làm bài gọn gàng, đúng giờ</li>
          <li>Giữ nhịp tập trung và tạo sự thoải mái khi học</li>
        </ul>
      </div>
    </aside>

    <!-- CỘT PHẢI -->
    <main class="right-column">
      <header class="header-block">
        <h1 class="header-name">Nguyễn Huỳnh Yến Nhi</h1>
        <p class="header-role">Trợ giảng Toán – Tiếng Việt cấp 1</p>
        <p class="header-education">Sinh viên trường Đại học Sư phạm Thành phố Hồ Chí Minh, Khoa Công Nghệ Thông Tin (2026-2030)</p>
        <p class="header-intro">
          Kiên nhẫn, nhẹ nhàng và tận tâm hỗ trợ các bé lớp 1–5 làm bài tập, rèn tính cẩn thận và tự tin hơn với Toán – Tiếng Việt mỗi ngày.
        </p>
      </header>

      <section class="right-section">
        <h2 class="right-title">Cách đồng hành cùng bé</h2>
        <ul class="detail-list">
          <li>Nhắc nhở nhẹ nhàng, kiên nhẫn khi bé viết chậm, sai chính tả hoặc nhầm phép tính</li>
          <li>Gợi mở bằng câu hỏi thay vì làm hộ để bé tự tư duy và nhớ bài lâu hơn</li>
          <li>Phối hợp sát sao theo hướng dẫn và kế hoạch của giáo viên đứng lớp</li>
        </ul>
      </section>

      <section class="right-section">
        <h2 class="right-title">Thế mạnh hỗ trợ</h2>
        <ul class="detail-list">
          <li>Yêu trẻ em, dễ gần với các bé</li>
          <li>Cẩn thận, đúng giờ, chủ động xem trước bài trước khi hỗ trợ lớp</li>
          <li>Từng có kinh nghiệm chăm sóc, đồng hành cùng các bé</li>
        </ul>
      </section>
    </main>
  </div>

</body>
</html>

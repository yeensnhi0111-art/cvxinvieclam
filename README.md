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
      background: linear-gradient(135deg, #fdf2f5 0%, #f5f7fa 55%, #fffaf0 100%);
      color: #3b3236;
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
      box-shadow: 0 10px 28px rgba(158, 86, 110, 0.1);
      display: flex;
      align-items: stretch;
      overflow: hidden;
      border: 1px solid #f2dbe2;
    }

    /* CỘT BÊN TRÁI - HỒNG PASTEL NHẸ NHÀNG */
    .left-column {
      width: 35%;
      background-color: #f9dce4;
      padding: 34px 26px;
      color: #4a373e;
      border-right: 1.5px solid #f0c5d2;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 20px;
    }

    .left-top-group {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .avatar-box {
      width: 164px;
      height: 164px;
      border-radius: 14px;
      overflow: hidden;
      border: 4px solid #ffffff;
      box-shadow: 0 5px 14px rgba(168, 82, 110, 0.18);
      background-color: #fcebf0;
    }

    .avatar-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .left-title {
      font-size: 13px;
      font-weight: 700;
      color: #9e415c;
      text-transform: uppercase;
      letter-spacing: 0.7px;
      margin-bottom: 10px;
      padding-bottom: 5px;
      border-bottom: 2px solid #fff3c4;
      display: flex;
      align-items: center;
      gap: 7px;
    }

    .edu-badge-card {
      background-color: #fff8fa;
      border: 1px solid #f0c2d0;
      border-left: 3.5px solid #b84c6c;
      border-radius: 8px;
      padding: 10px 12px;
      font-size: 12.8px;
      font-weight: 600;
      color: #473239;
    }

    .zalo-highlight {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background-color: #b84c6c;
      color: #ffffff;
      font-size: 13px;
      font-weight: 700;
      padding: 6px 12px;
      border-radius: 8px;
      margin-bottom: 10px;
      letter-spacing: 0.2px;
    }

    .contact-list {
      list-style: none;
      font-size: 13px;
      font-weight: 500;
      color: #4a373e;
    }

    .contact-list li {
      margin-bottom: 7px;
      word-break: break-word;
      display: flex;
      align-items: flex-start;
      gap: 7px;
    }

    .contact-list li:last-child {
      margin-bottom: 0;
    }

    .info-list {
      list-style: none;
      font-size: 13px;
      font-weight: 500;
      color: #4a373e;
    }

    .info-list li {
      position: relative;
      padding-left: 14px;
      margin-bottom: 7px;
    }

    .info-list li::before {
      content: "•";
      position: absolute;
      left: 0;
      color: #b84c6c;
      font-weight: 700;
    }

    .info-list li:last-child {
      margin-bottom: 0;
    }

    .sub-group-title {
      font-size: 13px;
      font-weight: 700;
      color: #9e415c;
      margin-top: 10px;
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .left-note-box {
      background-color: #fff8fa;
      border: 1px solid #f0c2d0;
      border-radius: 8px;
      padding: 10px 12px;
      font-size: 12.6px;
      font-weight: 500;
      color: #4a373e;
    }

    /* CỘT BÊN PHẢI */
    .right-column {
      width: 65%;
      padding: 34px 36px;
      background-color: #ffffff;
      display: flex;
      flex-direction: column;
      justify-content: flex-start;
      gap: 18px;
    }

    .header-block {
      padding-bottom: 16px;
      border-bottom: 2px solid #f7dce4;
    }

    .header-name {
      font-size: 26px;
      font-weight: 700;
      color: #9e415c;
      letter-spacing: 0.3px;
    }

    .header-role {
      display: inline-block;
      margin-top: 6px;
      margin-bottom: 9px;
      font-size: 13.5px;
      font-weight: 700;
      color: #9e415c;
      background-color: #fdf0f4;
      padding: 4px 12px;
      border-radius: 6px;
      border-left: 3.5px solid #c96482;
    }

    .header-intro {
      font-size: 13.4px;
      font-weight: 500;
      color: #4a4346;
    }

    .right-section {
      padding: 13px 16px;
      border-radius: 10px;
      background-color: #fffcfd;
      border: 1px solid #f6e2e8;
    }

    .right-title {
      font-size: 13.5px;
      font-weight: 700;
      color: #9e415c;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      margin-bottom: 9px;
      padding-bottom: 5px;
      border-bottom: 1.5px solid #f7dce4;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .detail-list {
      list-style: none;
      font-size: 13.3px;
      font-weight: 500;
      color: #3d373a;
    }

    .detail-list li {
      position: relative;
      padding-left: 16px;
      margin-bottom: 7px;
    }

    .detail-list li::before {
      content: "•";
      position: absolute;
      left: 0;
      color: #c96482;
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
        border-bottom: 1.5px solid #f0c5d2;
      }
      .right-column {
        padding: 26px 20px;
        gap: 16px;
      }
      .avatar-box {
        width: 148px;
        height: 148px;
        margin: 0 auto;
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
      <div class="left-top-group">
        <div class="avatar-box">
          <img src="MEITU_20260621_204322089.jpeg" alt="Ảnh đại diện Nguyễn Huỳnh Yến Nhi">
        </div>

        <div class="left-section">
          <h2 class="left-title">🎓 Học vấn</h2>
          <div class="edu-badge-card">
            Sinh viên trường Đại học Sư phạm Thành phố Hồ Chí Minh, Khoa Công Nghệ Thông Tin (2026-2030)
          </div>
        </div>

        <div class="left-section">
          <h2 class="left-title">📞 Liên hệ</h2>
          <ul class="contact-list">
            <li><span>📱</span><span>SĐT/Zalo: 0375361308</span></li>
            <li><span>✉️</span><span>Email: yeensnhi0111@gmail.com</span></li>
            <li><span>📍</span><span>Địa chỉ: Xã Tân Vĩnh Lộc, TPHCM</span></li>
          </ul>
        </div>

        <div class="left-section">
          <h2 class="left-title">📌 Hình thức &amp; Phạm vi hỗ trợ</h2>
          <ul class="info-list">
            <li>Hỗ trợ trực tiếp tại lớp / trung tâm / nhóm nhỏ</li>
            <li>Kèm bài, dò vở, hướng dẫn từng bước theo nhịp của từng bé</li>
          </ul>

          <p class="sub-group-title">🎒 Học sinh lớp 1 – 5:</p>
          <ul class="info-list">
            <li>Củng cố kiến thức Toán &amp; Tiếng Việt cơ bản</li>
            <li>Rèn thói quen làm bài gọn gàng, đúng giờ</li>
            <li>Giữ nhịp tập trung và tạo sự thoải mái khi học</li>
          </ul>
        </div>
      </div>

      <div class="left-note-box">
        <strong>Cam kết:</strong> Đúng giờ, trao đổi rõ ràng với giáo viên đứng lớp và phụ huynh về tiến độ của từng bé.
      </div>
    </aside>

    <!-- CỘT PHẢI -->
    <main class="right-column">
      <header class="header-block">
        <h1 class="header-name">Nguyễn Huỳnh Yến Nhi</h1>
        <p class="header-role">📚 Trợ giảng Toán – Tiếng Việt cấp 1</p>
        <p class="header-intro">
          Kiên nhẫn, nhẹ nhàng và tận tâm hỗ trợ các bé lớp 1–5 làm bài tập, rèn tính cẩn thận và tự tin hơn với Toán – Tiếng Việt mỗi ngày.
        </p>
      </header>

      <section class="right-section">
        <h2 class="right-title">🌱 Cách đồng hành cùng bé</h2>
        <ul class="detail-list">
          <li>Nhắc nhở nhẹ nhàng, kiên nhẫn khi bé viết chậm, sai chính tả hoặc nhầm phép tính</li>
          <li>Gợi mở bằng câu hỏi thay vì làm hộ để bé tự tư duy và nhớ bài lâu hơn</li>
          <li>Phối hợp sát sao theo hướng dẫn và kế hoạch của giáo viên đứng lớp</li>
        </ul>
      </section>

      <section class="right-section">
        <h2 class="right-title">📝 Hỗ trợ rèn Toán &amp; Tiếng Việt cấp 1</h2>
        <ul class="detail-list">
          <li>Tiếng Việt: luyện đọc trơn, viết đúng chính tả, mở rộng vốn từ và đọc hiểu đoạn văn ngắn</li>
          <li>Toán: ôn tập phép tính cơ bản, đặt tính rồi tính, rèn tính nhẩm và giải toán có lời văn</li>
          <li>Kiểm tra vở bài tập, chỉ ra lỗi sai cụ thể để bé sửa lại ngay ngắn, có hệ thống</li>
        </ul>
      </section>

      <section class="right-section">
        <h2 class="right-title">⭐ Thế mạnh hỗ trợ</h2>
        <ul class="detail-list">
          <li>Yêu thương, thân thiện, dễ gần với trẻ em</li>
          <li>Cẩn thận, đúng giờ, chủ động xem trước bài trước khi hỗ trợ lớp</li>
          <li>Từng có kinh nghiệm chăm sóc trẻ em</li>
        </ul>
      </section>

      <section class="right-section">
        <h2 class="right-title">🕒 Thời gian &amp; Thái độ làm việc</h2>
        <ul class="detail-list">
          <li>Linh hoạt sắp xếp theo các khung giờ chiều/tối hoặc cuối tuần phù hợp lịch học và lịch lớp</li>
          <li>Giữ tác phong nghiêm túc, trao đổi rõ ràng, minh bạch với giáo viên và phụ huynh</li>
        </ul>
      </section>
    </main>
  </div>

</body>
</html>

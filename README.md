<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CÔNG TY TNHH TM &amp; DV VẬN TẢI HOÀNG MINH | vantaihoangminh.com</title>
  <meta name="description" content="CÔNG TY TNHH TM &amp; DV VẬN TẢI HOÀNG MINH - Chuyên thuê xe tải chở đồ, chuyển trọ sinh viên giá rẻ, chuyển trọ trọn gói A-Z, chuyển nhà chung cư, văn phòng, bốc xếp tại Đà Nẵng. Hotline: 0345.834.343." />

  <!-- Ảnh thumbnail (logo trang web) khi chia sẻ link trên Facebook, Zalo -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://vantaihoangminh.com/" />
  <meta property="og:title" content="CÔNG TY TNHH TM &amp; DV VẬN TẢI HOÀNG MINH - vantaihoangminh.com" />
  <meta property="og:description" content="Dịch vụ thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển trọ sinh viên giá rẻ, chuyển nhà chung cư &amp; bốc xếp chuyên nghiệp tại Đà Nẵng. Hotline: 0345.834.343." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1xubXVHkdYw4NMb2QwjkZRbukxP-eRXp2&amp;sz=w1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1xubXVHkdYw4NMb2QwjkZRbukxP-eRXp2&amp;sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1xubXVHkdYw4NMb2QwjkZRbukxP-eRXp2&amp;sz=w200" />

  <!-- Google Fonts: Inter chuẩn rõ nét cho Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font Awesome 6 Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    // Cấu hình màu thương hiệu đồng bộ theo logo Vận Tải Hoàng Minh (Xanh Dương Đậm + Vàng Cam Vận Tải)
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0B3B75',     // Xanh navy chủ đạo
              dark: '#07274E',        // Xanh navy đậm cho banner & menu
              light: '#EBF3FC',       // Xanh nền nhẹ
              accent: '#E85D04',      // Cam đỏ nổi bật cho giá & nút CTA
              gold: '#F59E0B',        // Vàng cam điểm nhấn
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Đảm bảo giao diện tuyệt đối không tràn viền ngang, không lệch sang phải */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      background-color: #f8fafc;
      color: #1e293b;
      scroll-behavior: smooth;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
    .container-98 {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .container-98 {
        width: 98%;
        max-width: 98vw;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Kích thước chuẩn của 2 ảnh Banner:
       - Điện thoại: tỷ lệ 300 x 250 px (gọn, vừa mắt, không cắt chữ)
       - Máy tính: tỷ lệ 1920 x 1000 px (chuyên nghiệp, hai banner bằng nhau tuyệt đối) */
    .hero-slider-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      overflow: hidden;
      background-color: #07274E;
    }

    @media (min-width: 768px) {
      .hero-slider-box {
        aspect-ratio: 1920 / 1000;
        min-height: 360px;
      }
    }

    /* Hiệu ứng trượt ngang mượt mà */
    .hero-slide-item {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      transition: transform 0.7s cubic-bezier(0.25, 0.8, 0.25, 1), opacity 0.5s ease;
    }

    /* Menu Dropdown trên máy tính mượt kiểu Flatsome */
    .nav-dropdown-parent {
      position: relative;
    }

    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      pointer-events: none;
    }

    .nav-dropdown-parent:hover .nav-dropdown-menu,
    .nav-dropdown-parent.is-open .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
      pointer-events: auto;
    }

    /* Huy hiệu % giảm giá chuẩn Flatsome góc trái trên */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: #E85D04;
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      padding: 6px 7px;
      border-radius: 9999px;
      min-width: 38px;
      text-align: center;
      box-shadow: 0 2px 6px rgba(232, 93, 4, 0.35);
    }

    /* Đường gạch tiêu đề section chuẩn Flatsome */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
    }

    .flatsome-section-title::before,
    .flatsome-section-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background: #e2e8f0;
      max-width: 140px;
    }

    /* Nút liên hệ nổi bật có hiệu ứng nhịp nhẹ */
    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(232, 93, 4, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(232, 93, 4, 0); }
      100% { box-shadow: 0 0 0 0 rgba(232, 93, 4, 0); }
    }

    .pulse-hotline {
      animation: pulseRing 2s infinite;
    }
  </style>
</head>

<body class="antialiased selection:bg-brand-primary selection:text-white">

  <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG, KHÔNG NÚT GỌI NGAY, KHÔNG UXBUILDER BAR) ==================== -->
  <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">

    <!-- HÀNG TRÊN: LOGO GỌN NHỎ + TÌM KIẾM + GIỎ HÀNG -->
    <div class="container-98 py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">

        <!-- Trái: Nút Menu Mobile + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0 min-w-0">
          <button
            id="mobileMenuBtn"
            type="button"
            aria-label="Mở danh mục"
            class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light transition"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 group min-w-0">
            <img
              src="https://drive.google.com/thumbnail?id=1xubXVHkdYw4NMb2QwjkZRbukxP-eRXp2&sz=w400"
              data-drive-id="1xubXVHkdYw4NMb2QwjkZRbukxP-eRXp2"
              alt="Logo Vận Tải Hoàng Minh"
              onerror="handleDriveImageError(this, 'LOGO')"
              class="h-9 sm:h-11 w-auto max-w-[110px] object-contain rounded-md bg-white p-0.5 border border-slate-100 shrink-0"
            />
            <div class="hidden sm:flex flex-col leading-tight min-w-0">
              <span class="text-[13px] md:text-[14px] font-extrabold text-brand-primary tracking-tight uppercase truncate">
                Vận Tải Hoàng Minh
              </span>
              <span class="text-[11px] font-medium text-slate-500 truncate">
                vantaihoangminh.com
              </span>
            </div>
          </a>
        </div>

        <!-- Giữa: Thanh tìm kiếm chuẩn Flatsome -->
        <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-4">
          <div class="relative flex items-center w-full">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm dịch vụ chuyển trọ, xe tải..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary text-white flex items-center justify-center hover:bg-brand-dark transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </div>
        </form>

        <!-- Phải: Giỏ hàng chuẩn Flatsome (Không đặt nút Gọi ngay để tránh tràn viền) -->
        <div class="flex items-center shrink-0">
          <button
            id="openCartBtn"
            type="button"
            class="flex items-center gap-2 px-2.5 sm:px-3.5 py-2 rounded-full border border-slate-200 hover:border-brand-primary hover:bg-brand-light transition text-brand-primary"
          >
            <div class="relative">
              <i class="fa-solid fa-cart-shopping text-base sm:text-lg"></i>
              <span
                id="cartCountBadge"
                class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold flex items-center justify-center"
              >0</span>
            </div>
            <div class="hidden md:flex flex-col items-start leading-none">
              <span class="text-[11px] text-slate-500 font-medium">Giỏ dịch vụ</span>
              <span id="headerCartTotal" class="text-[12px] font-bold text-brand-primary mt-0.5">0đ</span>
            </div>
          </button>
        </div>

      </div>
    </div>

    <!-- HÀNG DƯỚI: DANH MỤC TRANG WEB (MÁY TÍNH 1 HÀNG GỌN KHÔNG XUỐNG DÒNG + DROPDOWN) -->
    <nav class="hidden lg:block bg-brand-primary text-white w-full">
      <div class="container-98">
        <ul class="flex items-center justify-center gap-1 xl:gap-3 py-0 m-0 list-none">

          <!-- 1. TRANG CHỦ -->
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-3.5 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark hover:text-brand-gold transition rounded-t-md">
              TRANG CHỦ
            </a>
          </li>

          <!-- 2. DỊCH VỤ (Có Dropdown 6 dịch vụ con) -->
          <li class="nav-dropdown-parent shrink-0">
            <button type="button" onclick="toggleDesktopDropdown(this)" class="flex items-center gap-1.5 px-3.5 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark hover:text-brand-gold transition rounded-t-md">
              <span>DỊCH VỤ</span>
              <i class="fa-solid fa-chevron-down text-[10px]"></i>
            </button>
            <div class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50">
              <a href="#dich-vu" onclick="filterByCategory('thue-xe-tai')" class="flex items-center gap-2.5 px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-primary transition">
                <i class="fa-solid fa-truck text-brand-accent w-4"></i>
                <span>Thuê xe tải chở đồ</span>
              </a>
              <a href="#dich-vu" onclick="filterByCategory('chuyen-tro-tron-goi')" class="flex items-center gap-2.5 px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-primary transition">
                <i class="fa-solid fa-box-open text-brand-accent w-4"></i>
                <span>Chuyển trọ trọn gói (A-Z)</span>
              </a>
              <a href="#dich-vu" onclick="filterByCategory('chuyen-tro-sinh-vien')" class="flex items-center gap-2.5 px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-primary transition">
                <i class="fa-solid fa-graduation-cap text-brand-accent w-4"></i>
                <span>Chuyển phòng trọ sinh viên (Giá rẻ)</span>
              </a>
              <a href="#dich-vu" onclick="filterByCategory('chuyen-nha-chung-cu')" class="flex items-center gap-2.5 px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-primary transition">
                <i class="fa-solid fa-building text-brand-accent w-4"></i>
                <span>Chuyển nhà / Căn hộ chung cư</span>
              </a>
              <a href="#dich-vu" onclick="filterByCategory('chuyen-van-phong')" class="flex items-center gap-2.5 px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-primary transition">
                <i class="fa-solid fa-briefcase text-brand-accent w-4"></i>
                <span>Chuyển văn phòng nhỏ</span>
              </a>
              <a href="#dich-vu" onclick="filterByCategory('boc-xep-thao-lap')" class="flex items-center gap-2.5 px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-primary transition">
                <i class="fa-solid fa-screwdriver-wrench text-brand-accent w-4"></i>
                <span>Dịch vụ bốc xếp / Tháo lắp nội thất</span>
              </a>
            </div>
          </li>

          <!-- 3. BẢNG GIÁ (Có Dropdown 3 mục bảng giá) -->
          <li class="nav-dropdown-parent shrink-0">
            <button type="button" onclick="toggleDesktopDropdown(this)" class="flex items-center gap-1.5 px-3.5 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark hover:text-brand-gold transition rounded-t-md">
              <span>BẢNG GIÁ</span>
              <i class="fa-solid fa-chevron-down text-[10px]"></i>
            </button>
            <div class="nav-dropdown-menu absolute left-0 top-full w-80 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50">
              <a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="flex items-center gap-2.5 px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-primary transition">
                <i class="fa-solid fa-weight-scale text-brand-accent w-4"></i>
                <span>Bảng giá thuê xe theo tải trọng (500kg - 2 tấn)</span>
              </a>
              <a href="#bang-gia" onclick="switchPriceTab('tab-tron-goi')" class="flex items-center gap-2.5 px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-primary transition">
                <i class="fa-solid fa-tags text-brand-accent w-4"></i>
                <span>Bảng giá gói chuyển trọ trọn gói</span>
              </a>
              <a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="flex items-center gap-2.5 px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-primary transition">
                <i class="fa-solid fa-receipt text-brand-accent w-4"></i>
                <span>Phụ phí (phí chờ, đi tỉnh, bưng bê lên lầu)</span>
              </a>
            </div>
          </li>

          <!-- 4. QUY TRÌNH -->
          <li class="shrink-0">
            <a href="#quy-trinh" class="block px-3.5 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark hover:text-brand-gold transition rounded-t-md">
              QUY TRÌNH
            </a>
          </li>

          <!-- 5. TIN TỨC -->
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-3.5 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark hover:text-brand-gold transition rounded-t-md">
              TIN TỨC
            </a>
          </li>

          <!-- 6. LIÊN HỆ -->
          <li class="shrink-0">
            <a href="#lien-he" class="block px-3.5 py-3 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-dark hover:text-brand-gold transition rounded-t-md">
              LIÊN HỆ
            </a>
          </li>

        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC GỌN TRÊN ĐIỆN THOẠI (Có nút Dropdown trực quan, không tràn ngang) -->
    <div class="lg:hidden bg-brand-primary text-white border-t border-white/10">
      <div class="container-98 flex items-center justify-between py-1.5">
        <button
          id="mobileQuickBarToggle"
          type="button"
          class="flex items-center gap-2 text-[12px] font-semibold uppercase tracking-wide py-1 px-2 rounded hover:bg-brand-dark transition"
        >
          <i class="fa-solid fa-list-ul text-brand-gold"></i>
          <span>Danh mục dịch vụ</span>
          <i id="mobileQuickChevron" class="fa-solid fa-chevron-down text-[10px] transition-transform"></i>
        </button>
        <a href="#bao-gia-nhanh" class="text-[11px] font-semibold bg-brand-accent text-white px-2.5 py-1 rounded-full">
          Báo giá nhanh
        </a>
      </div>

      <!-- Menu Dropdown mở gọn ngay trên điện thoại -->
      <div id="mobileDropdownNav" class="hidden bg-white text-slate-800 border-t border-slate-200 shadow-lg max-h-[75vh] overflow-y-auto">
        <ul class="divide-y divide-slate-100 text-[13px] font-semibold">
          <li>
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light text-brand-primary">
              TRANG CHỦ
            </a>
          </li>
          <li>
            <button type="button" onclick="toggleMobileSubmenu('mobSubDichVu', 'mobIconDichVu')" class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light text-brand-primary">
              <span>DỊCH VỤ</span>
              <i id="mobIconDichVu" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
            </button>
            <ul id="mobSubDichVu" class="hidden bg-slate-50 border-t border-slate-100 font-medium text-[12.5px]">
              <li><a href="#dich-vu" onclick="filterByCategory('thue-xe-tai'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-accent">• Thuê xe tải chở đồ</a></li>
              <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-tron-goi'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-accent">• Chuyển trọ trọn gói (A-Z)</a></li>
              <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-sinh-vien'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-accent">• Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
              <li><a href="#dich-vu" onclick="filterByCategory('chuyen-nha-chung-cu'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-accent">• Chuyển nhà / Căn hộ chung cư</a></li>
              <li><a href="#dich-vu" onclick="filterByCategory('chuyen-van-phong'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-accent">• Chuyển văn phòng nhỏ</a></li>
              <li><a href="#dich-vu" onclick="filterByCategory('boc-xep-thao-lap'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-accent">• Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
            </ul>
          </li>
          <li>
            <button type="button" onclick="toggleMobileSubmenu('mobSubBangGia', 'mobIconBangGia')" class="w-full flex items-center justify-between px-4 py-3 hover:bg-brand-light text-brand-primary">
              <span>BẢNG GIÁ</span>
              <i id="mobIconBangGia" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
            </button>
            <ul id="mobSubBangGia" class="hidden bg-slate-50 border-t border-slate-100 font-medium text-[12.5px]">
              <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-accent">• Bảng giá thuê xe theo tải trọng</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('tab-tron-goi'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-accent">• Bảng giá gói chuyển trọ trọn gói</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi'); closeMobileMenu();" class="block pl-7 pr-4 py-2.5 hover:text-brand-accent">• Phụ phí (chờ, đi tỉnh, lên lầu)</a></li>
            </ul>
          </li>
          <li>
            <a href="#quy-trinh" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light text-brand-primary">
              QUY TRÌNH
            </a>
          </li>
          <li>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light text-brand-primary">
              TIN TỨC
            </a>
          </li>
          <li>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 hover:bg-brand-light text-brand-primary">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </div>
  </header>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main id="trang-chu" class="w-full">

    <!-- ==================== 2 ẢNH BANNER TỰ TRƯỢT SANG PHẢI 3 GIÂY (1920x1000 PC / 300x250 MOBILE) ==================== -->
    <section class="container-98 pt-3 sm:pt-4">
      <div id="heroSlider" class="hero-slider-box rounded-xl shadow-md border border-slate-200 select-none">

        <!-- SLIDE 1 -->
        <div class="hero-slide-item" data-slide="0">
          <!-- Nền tối đậm + ảnh thực tế làm mờ nhẹ để chữ luôn nổi bật tuyệt đối -->
          <img
            src="https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w1200"
            data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
            alt="Dịch vụ thuê xe tải chuyển trọ Đà Nẵng Hoàng Minh"
            onerror="handleDriveImageError(this, 'VAN TAI HOANG MINH')"
            class="absolute inset-0 w-full h-full object-cover opacity-30"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#051a38]/95 via-[#092b5a]/90 to-[#061e40]/85"></div>

          <!-- Nội dung chữ và ảnh nằm trọn bên trong, cách xa viền banner ở cả Mobile (300x250) và Desktop (1920x1000) -->
          <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28">
            <div class="grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-10 w-full">

              <!-- Cột chữ nổi bật, cách xa viền -->
              <div class="md:col-span-7 text-left space-y-2 sm:space-y-4">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold">
                  CÔNG TY TNHH TM &amp; DV VẬN TẢI HOÀNG MINH
                </p>
                <h1 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight">
                  CHUYỂN TRỌ TRỌN GÓI &amp; THUÊ XE TẢI ĐÀ NẴNG
                </h1>
                <p class="text-[11px] sm:text-sm md:text-base text-slate-200 leading-relaxed max-w-xl">
                  Xe tải 500kg – 2 tấn đời mới có mặt sau 15 phút. Giá ưu đãi sinh viên, phục vụ tận tâm 24/7 tại Liên Chiểu &amp; toàn TP Đà Nẵng.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1 sm:pt-2">
                  <a href="#bao-gia-nhanh" class="inline-flex items-center gap-1.5 bg-brand-accent hover:bg-orange-600 text-white text-[11px] sm:text-sm font-bold px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg shadow-lg transition">
                    <i class="fa-solid fa-paper-plane"></i>
                    <span>Nhận báo giá ngay</span>
                  </a>
                  <a href="#bang-gia" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] sm:text-sm font-semibold px-3.5 py-2 sm:px-5 sm:py-3 rounded-lg transition">
                    <span>Xem bảng giá</span>
                  </a>
                </div>
              </div>

              <!-- Khung ảnh thực tế nằm gọn bên phải trên màn hình lớn -->
              <div class="hidden md:flex md:col-span-5 justify-end">
                <div class="w-full max-w-md aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-brand-dark">
                  <img
                    src="https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w1000"
                    data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                    alt="Xe tải chở đồ Vận Tải Hoàng Minh"
                    onerror="handleDriveImageError(this, 'XE TAI HOANG MINH')"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>

            </div>
          </div>
        </div>

        <!-- SLIDE 2 -->
        <div class="hero-slide-item" data-slide="1">
          <img
            src="https://drive.google.com/thumbnail?id=1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0&sz=w1200"
            data-drive-id="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
            alt="Chuyển nhà trọn gói A-Z và bốc xếp Đà Nẵng"
            onerror="handleDriveImageError(this, 'CHUYEN NHA TRON GOI')"
            class="absolute inset-0 w-full h-full object-cover opacity-30"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#0a1931]/95 via-[#102c57]/90 to-[#091e3a]/85"></div>

          <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28">
            <div class="grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-10 w-full">

              <!-- Cột chữ nổi bật, cách xa viền -->
              <div class="md:col-span-7 text-left space-y-2 sm:space-y-4">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold">
                  UY TÍN - NHANH CHÓNG - KHÔNG PHÁT SINH CHI PHÍ
                </p>
                <h2 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight">
                  CHUYỂN NHÀ, CHUNG CƯ &amp; THÁO LẮP NỘI THẤT A-Z
                </h2>
                <p class="text-[11px] sm:text-sm md:text-base text-slate-200 leading-relaxed max-w-xl">
                  Đội ngũ nhân viên bốc xếp khỏe mạnh, tháo lắp giường tủ, điều hòa chuyên nghiệp. Cam kết bảo vệ đồ đạc an toàn 100%.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3 pt-1 sm:pt-2">
                  <a href="#dich-vu" class="inline-flex items-center gap-1.5 bg-brand-gold hover:bg-amber-500 text-slate-950 text-[11px] sm:text-sm font-bold px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg shadow-lg transition">
                    <i class="fa-solid fa-truck-fast"></i>
                    <span>Xem các gói dịch vụ</span>
                  </a>
                  <a href="tel:0345834343" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] sm:text-sm font-semibold px-3.5 py-2 sm:px-5 sm:py-3 rounded-lg transition">
                    <i class="fa-solid fa-phone"></i>
                    <span>0345.834.343</span>
                  </a>
                </div>
              </div>

              <!-- Khung ảnh thực tế nằm gọn bên phải trên màn hình lớn -->
              <div class="hidden md:flex md:col-span-5 justify-end">
                <div class="w-full max-w-md aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-brand-dark">
                  <img
                    src="https://drive.google.com/thumbnail?id=1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0&sz=w1000"
                    data-drive-id="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                    alt="Chuyển trọ trọn gói A-Z Hoàng Minh"
                    onerror="handleDriveImageError(this, 'CHUYEN TRO A-Z')"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>

            </div>
          </div>
        </div>

        <!-- Nút điều hướng Trái / Phải nhỏ gọn sát viền nhẹ -->
        <button
          id="prevSlideBtn"
          type="button"
          aria-label="Banner trước"
          class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/40 hover:bg-brand-accent text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
        </button>
        <button
          id="nextSlideBtn"
          type="button"
          aria-label="Banner tiếp theo"
          class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/40 hover:bg-brand-accent text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
        </button>

        <!-- Chấm tròn chỉ báo Slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" class="slider-dot w-6 h-1.5 rounded-full bg-brand-gold transition-all" aria-label="Slide 1"></button>
          <button type="button" onclick="goToSlide(1)" class="slider-dot w-2.5 h-1.5 rounded-full bg-white/50 transition-all" aria-label="Slide 2"></button>
        </div>

      </div>
    </section>

    <!-- ==================== DANH MỤC DỊCH VỤ / SẢN PHẨM CHUẨN FLATSOME ==================== -->
    <section id="dich-vu" class="container-98 py-8 sm:py-10">

      <!-- Tiêu đề Section chuẩn Flatsome -->
      <div class="text-center mb-5">
        <h2 class="flatsome-section-title text-base sm:text-xl font-extrabold text-brand-primary uppercase tracking-wide">
          Dịch Vụ Vận Tải Hoàng Minh
        </h2>
        <p class="text-xs sm:text-sm text-slate-500 mt-1">
          Lựa chọn gói thuê xe tải, chuyển trọ và bốc xếp phù hợp tại Đà Nẵng
        </p>
      </div>

      <!-- Thanh lọc danh mục chữ nhỏ gọn trên trang chủ -->
      <div id="categoryFilterBar" class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6">
        <button type="button" data-cat="all" onclick="filterByCategory('all')" class="cat-pill active px-3 py-1.5 rounded-full text-[11px] sm:text-[12px] font-semibold bg-brand-primary text-white border border-brand-primary transition">
          Tất cả dịch vụ
        </button>
        <button type="button" data-cat="thue-xe-tai" onclick="filterByCategory('thue-xe-tai')" class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-[12px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition">
          Thuê xe tải chở đồ
        </button>
        <button type="button" data-cat="chuyen-tro-tron-goi" onclick="filterByCategory('chuyen-tro-tron-goi')" class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-[12px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition">
          Chuyển trọ trọn gói (A-Z)
        </button>
        <button type="button" data-cat="chuyen-tro-sinh-vien" onclick="filterByCategory('chuyen-tro-sinh-vien')" class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-[12px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition">
          Chuyển trọ sinh viên
        </button>
        <button type="button" data-cat="chuyen-nha-chung-cu" onclick="filterByCategory('chuyen-nha-chung-cu')" class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-[12px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition">
          Chuyển nhà / Chung cư
        </button>
        <button type="button" data-cat="chuyen-van-phong" onclick="filterByCategory('chuyen-van-phong')" class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-[12px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition">
          Chuyển văn phòng nhỏ
        </button>
        <button type="button" data-cat="boc-xep-thao-lap" onclick="filterByCategory('boc-xep-thao-lap')" class="cat-pill px-3 py-1.5 rounded-full text-[11px] sm:text-[12px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition">
          Bốc xếp / Tháo lắp
        </button>
      </div>

      <!-- Lưới sản phẩm chuẩn Flatsome: 2 cột trên điện thoại, 4 cột trên máy tính -->
      <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
        <!-- Dữ liệu thẻ dịch vụ sẽ được render bằng JavaScript -->
      </div>

      <!-- Thông báo khi tìm kiếm không có kết quả -->
      <div id="emptySearchBox" class="hidden text-center py-10 bg-white rounded-xl border border-slate-200 mt-4">
        <i class="fa-solid fa-magnifying-glass text-2xl text-slate-400 mb-2"></i>
        <p class="text-sm text-slate-600 font-medium">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</p>
        <button type="button" onclick="resetSearch()" class="mt-3 px-4 py-1.5 text-xs font-semibold bg-brand-primary text-white rounded-lg">
          Xem tất cả dịch vụ
        </button>
      </div>

    </section>

    <!-- ==================== BẢNG GIÁ CÔNG KHAI (3 MỤC CHUẨN FLATSOME TAB) ==================== -->
    <section id="bang-gia" class="bg-white border-y border-slate-200 py-8 sm:py-10 w-full">
      <div class="container-98">

        <div class="text-center mb-6">
          <h2 class="flatsome-section-title text-base sm:text-xl font-extrabold text-brand-primary uppercase tracking-wide">
            Bảng Giá Vận Chuyển Minh Bạch
          </h2>
          <p class="text-xs sm:text-sm text-slate-500 mt-1">
            Báo giá trọn gói rõ ràng trước khi chạy xe – Cam kết không phát sinh chi phí
          </p>
        </div>

        <!-- Tabs chuyển đổi 3 nhóm bảng giá -->
        <div class="flex flex-wrap items-center justify-center gap-2 mb-6">
          <button type="button" onclick="switchPriceTab('tab-tai-trong')" data-price-tab="tab-tai-trong" class="price-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-brand-primary text-white transition">
            1. Thuê xe theo tải trọng
          </button>
          <button type="button" onclick="switchPriceTab('tab-tron-goi')" data-price-tab="tab-tron-goi" class="price-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition">
            2. Gói chuyển trọ trọn gói
          </button>
          <button type="button" onclick="switchPriceTab('tab-phu-phi')" data-price-tab="tab-phu-phi" class="price-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition">
            3. Phụ phí (Chờ, Đi tỉnh, Lên lầu)
          </button>
        </div>

        <!-- BẢNG 1: Bảng giá thuê xe theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn) -->
        <div id="tab-tai-trong" class="price-tab-panel">
          <div class="overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-brand-primary text-white">
                  <th class="py-3 px-3 sm:px-4 font-semibold">Loại xe tải trọng</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold">Kích thước thùng (D×R×C)</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold">Giá mở cửa (≤ 4km)</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold">Từ km thứ 5 trở đi</th>
                  <th class="py-3 px-3 sm:px-4 font-semibold text-center">Đặt xe</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 bg-white">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">Xe tải 500kg (Thùng kín / Bạt)</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-600">2.0m × 1.4m × 1.4m</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent">200.000đ</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-700">12.000đ / km</td>
                  <td class="py-3 px-3 sm:px-4 text-center">
                    <button type="button" onclick="selectQuoteService('Thuê xe tải chở đồ', 'Xe tải 500kg')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white font-semibold text-xs transition">
                      Chọn xe
                    </button>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">Xe tải 1 tấn (Phổ biến nhất)</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-600">2.8m × 1.6m × 1.6m</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent">280.000đ</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-700">14.000đ / km</td>
                  <td class="py-3 px-3 sm:px-4 text-center">
                    <button type="button" onclick="selectQuoteService('Thuê xe tải chở đồ', 'Xe tải 1 tấn')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white font-semibold text-xs transition">
                      Chọn xe
                    </button>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">Xe tải 1.5 tấn (Chuyển nhà / Trọ lớn)</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-600">3.5m × 1.7m × 1.7m</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent">380.000đ</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-700">16.000đ / km</td>
                  <td class="py-3 px-3 sm:px-4 text-center">
                    <button type="button" onclick="selectQuoteService('Thuê xe tải chở đồ', 'Xe tải 1.5 tấn')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white font-semibold text-xs transition">
                      Chọn xe
                    </button>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-primary">Xe tải 2 tấn (Chung cư / Văn phòng)</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-600">4.3m × 1.8m × 1.85m</td>
                  <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent">480.000đ</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-700">18.000đ / km</td>
                  <td class="py-3 px-3 sm:px-4 text-center">
                    <button type="button" onclick="selectQuoteService('Thuê xe tải chở đồ', 'Xe tải 2 tấn')" class="px-3 py-1.5 rounded-md bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white font-semibold text-xs transition">
                      Chọn xe
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- BẢNG 2: Bảng giá gói chuyển trọ trọn gói -->
        <div id="tab-tron-goi" class="price-tab-panel hidden">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div class="rounded-xl border border-slate-200 p-4 bg-slate-50 flex flex-col justify-between">
              <div>
                <h3 class="text-sm font-bold text-brand-primary uppercase">Gói Sinh Viên Tiết Kiệm</h3>
                <p class="text-xs text-slate-500 mt-1">Phòng trọ nhỏ, ít đồ, khoảng cách &lt; 8km</p>
                <div class="mt-3 flex items-baseline gap-2">
                  <span class="text-xs line-through text-slate-400">300.000đ</span>
                  <span class="text-lg font-extrabold text-brand-accent">240.000đ</span>
                </div>
                <ul class="mt-3 space-y-1.5 text-xs text-slate-600">
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe tải 500kg – 1 tấn</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Tài xế hỗ trợ sắp xếp thùng xe</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Miễn phí chờ 30 phút</li>
                </ul>
              </div>
              <button type="button" onclick="selectQuoteService('Chuyển phòng trọ sinh viên (Giá rẻ)', 'Xe tải 500kg')" class="mt-4 w-full py-2 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition">
                Đặt gói này
              </button>
            </div>

            <div class="rounded-xl border-2 border-brand-primary p-4 bg-white shadow-sm flex flex-col justify-between">
              <div>
                <h3 class="text-sm font-bold text-brand-primary uppercase">Gói Chuyển Trọ Trọn Gói A-Z</h3>
                <p class="text-xs text-slate-500 mt-1">Phòng trọ có tủ lạnh, máy giặt, nệm, kệ</p>
                <div class="mt-3 flex items-baseline gap-2">
                  <span class="text-xs line-through text-slate-400">600.000đ</span>
                  <span class="text-lg font-extrabold text-brand-accent">490.000đ</span>
                </div>
                <ul class="mt-3 space-y-1.5 text-xs text-slate-600">
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe tải 1 tấn – 1.5 tấn + 2 nhân viên</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Bốc xếp trọn gói từ phòng ra xe</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hỗ trợ bọc màng PE chống trầy</li>
                </ul>
              </div>
              <button type="button" onclick="selectQuoteService('Chuyển trọ trọn gói (A-Z)', 'Xe tải 1 tấn')" class="mt-4 w-full py-2 rounded-lg bg-brand-accent hover:bg-orange-600 text-white text-xs font-bold transition">
                Đặt gói này
              </button>
            </div>

            <div class="rounded-xl border border-slate-200 p-4 bg-slate-50 flex flex-col justify-between">
              <div>
                <h3 class="text-sm font-bold text-brand-primary uppercase">Gói Chuyển Nhà / Chung Cư</h3>
                <p class="text-xs text-slate-500 mt-1">Căn hộ 1–3 phòng ngủ, nhiều nội thất</p>
                <div class="mt-3 flex items-baseline gap-2">
                  <span class="text-xs line-through text-slate-400">1.500.000đ</span>
                  <span class="text-lg font-extrabold text-brand-accent">1.250.000đ</span>
                </div>
                <ul class="mt-3 space-y-1.5 text-xs text-slate-600">
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe tải 1.5 – 2 tấn + 3–4 nhân viên</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Tháo lắp giường, tủ, tivi, máy giặt</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Tặng thùng carton &amp; băng keo</li>
                </ul>
              </div>
              <button type="button" onclick="selectQuoteService('Chuyển nhà / Căn hộ chung cư', 'Xe tải 2 tấn')" class="mt-4 w-full py-2 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition">
                Đặt gói này
              </button>
            </div>

            <div class="rounded-xl border border-slate-200 p-4 bg-slate-50 flex flex-col justify-between">
              <div>
                <h3 class="text-sm font-bold text-brand-primary uppercase">Gói Văn Phòng Nhỏ</h3>
                <p class="text-xs text-slate-500 mt-1">Bàn ghế làm việc, máy tính, hồ sơ</p>
                <div class="mt-3 flex items-baseline gap-2">
                  <span class="text-xs line-through text-slate-400">1.800.000đ</span>
                  <span class="text-lg font-extrabold text-brand-accent">1.490.000đ</span>
                </div>
                <ul class="mt-3 space-y-1.5 text-xs text-slate-600">
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe tải 2 tấn + đội tháo lắp bàn ghế</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Phân loại, đóng gói thiết bị an toàn</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hỗ trợ xuất hóa đơn VAT công ty</li>
                </ul>
              </div>
              <button type="button" onclick="selectQuoteService('Chuyển văn phòng nhỏ', 'Xe tải 2 tấn')" class="mt-4 w-full py-2 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition">
                Đặt gói này
              </button>
            </div>
          </div>
        </div>

        <!-- BẢNG 3: Phụ phí (Phí chờ, phí đi tỉnh, phí bưng bê lên lầu) -->
        <div id="tab-phu-phi" class="price-tab-panel hidden">
          <div class="overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-brand-primary text-white">
                  <th class="py-3 px-4 font-semibold">Hạng mục phụ phí</th>
                  <th class="py-3 px-4 font-semibold">Mức phí tham khảo</th>
                  <th class="py-3 px-4 font-semibold">Ghi chú áp dụng</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 bg-white">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Phí chờ xe</td>
                  <td class="py-3 px-4 font-bold text-brand-accent">60.000đ / giờ</td>
                  <td class="py-3 px-4 text-slate-600">Miễn phí 45 phút đầu tiên cho quá trình xếp dỡ đồ đạc.</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Phí bưng bê lên lầu (Thang bộ)</td>
                  <td class="py-3 px-4 font-bold text-brand-accent">50.000đ – 80.000đ / tầng</td>
                  <td class="py-3 px-4 text-slate-600">Tính theo số lượng đồ nặng; miễn phí nếu có thang máy vận chuyển.</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Phí hẻm nhỏ (Xe không vào tận cửa &gt; 30m)</td>
                  <td class="py-3 px-4 font-bold text-brand-accent">50.000đ – 100.000đ</td>
                  <td class="py-3 px-4 text-slate-600">Trang bị sẵn xe đẩy tay chuyên dụng hỗ trợ trung chuyển đồ.</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Phí đi tỉnh (Quảng Nam, Hội An, Tam Kỳ, Huế...)</td>
                  <td class="py-3 px-4 font-bold text-brand-accent">Giảm 20% giá km đường dài</td>
                  <td class="py-3 px-4 text-slate-600">Báo giá trọn gói 1 chiều hoặc 2 chiều đã bao gồm phí cầu đường.</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Tháo lắp máy lạnh / giường tủ lớn</td>
                  <td class="py-3 px-4 font-bold text-brand-accent">150.000đ – 300.000đ / bộ</td>
                  <td class="py-3 px-4 text-slate-600">Thợ kỹ thuật có đầy đủ dụng cụ, đảm bảo nguyên trạng khi lắp lại.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

      </div>
    </section>

    <!-- ==================== QUY TRÌNH ĐẶT XE & VẬN CHUYỂN ==================== -->
    <section id="quy-trinh" class="container-98 py-8 sm:py-10">
      <div class="text-center mb-6">
        <h2 class="flatsome-section-title text-base sm:text-xl font-extrabold text-brand-primary uppercase tracking-wide">
          Quy Trình Đặt Xe &amp; Vận Chuyển
        </h2>
        <p class="text-xs sm:text-sm text-slate-500 mt-1">
          4 bước đơn giản, nhanh gọn – Đúng giờ từng phút tại Đà Nẵng
        </p>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
        <div class="bg-white rounded-xl border border-slate-200 p-4 text-center shadow-sm">
          <div class="w-11 h-11 mx-auto rounded-full bg-brand-primary text-white font-extrabold text-base flex items-center justify-center mb-3">
            01
          </div>
          <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Tiếp Nhận &amp; Báo Giá</h3>
          <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
            Gọi Hotline/Zalo <strong>0345.834.343</strong> hoặc điền form báo giá. Tư vấn chọn loại xe tối ưu chi phí nhất.
          </p>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 p-4 text-center shadow-sm">
          <div class="w-11 h-11 mx-auto rounded-full bg-brand-primary text-white font-extrabold text-base flex items-center justify-center mb-3">
            02
          </div>
          <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Điều Xe &amp; Đóng Gói</h3>
          <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
            Xe tải và nhân viên bốc xếp có mặt đúng hẹn sau 15–30 phút, hỗ trợ tháo lắp và bọc lót đồ dễ vỡ cẩn thận.
          </p>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 p-4 text-center shadow-sm">
          <div class="w-11 h-11 mx-auto rounded-full bg-brand-primary text-white font-extrabold text-base flex items-center justify-center mb-3">
            03
          </div>
          <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Vận Chuyển An Toàn</h3>
          <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
            Tài xế thông thạo mọi tuyến đường, kiệt hẻm Đà Nẵng. Sắp xếp thùng xe khoa học, chống xê dịch trầy xước.
          </p>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 p-4 text-center shadow-sm">
          <div class="w-11 h-11 mx-auto rounded-full bg-brand-accent text-white font-extrabold text-base flex items-center justify-center mb-3">
            04
          </div>
          <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Nghiệm Thu &amp; Thanh Toán</h3>
          <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
            Bàn giao, sắp xếp đồ đạc vào vị trí mới theo yêu cầu. Khách hàng kiểm tra hài lòng mới thanh toán đúng báo giá.
          </p>
        </div>
      </div>
    </section>

    <!-- ==================== FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="bao-gia-nhanh" class="bg-brand-dark text-white py-9 sm:py-12 w-full">
      <div class="container-98">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">

          <!-- Cột thông tin cam kết -->
          <div class="lg:col-span-5 space-y-4">
            <h2 class="text-lg sm:text-2xl font-extrabold uppercase tracking-wide text-white">
              Yêu Cầu Báo Giá &amp; Đặt Xe Nhanh
            </h2>
            <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
              Để lại thông tin lộ trình và loại đồ cần chuyển, điều phối viên của <strong>CÔNG TY TNHH TM &amp; DV VẬN TẢI HOÀNG MINH</strong> sẽ gọi lại báo giá chính xác chỉ sau 5 phút.
            </p>
            <div class="space-y-2.5 text-xs sm:text-sm">
              <div class="flex items-center gap-3">
                <span class="w-8 h-8 rounded-lg bg-white/10 text-brand-gold flex items-center justify-center shrink-0">
                  <i class="fa-solid fa-clock"></i>
                </span>
                <span>Phục vụ 24/7 kể cả Chủ nhật, ngày lễ và buổi tối</span>
              </div>
              <div class="flex items-center gap-3">
                <span class="w-8 h-8 rounded-lg bg-white/10 text-brand-gold flex items-center justify-center shrink-0">
                  <i class="fa-solid fa-shield-halved"></i>
                </span>
                <span>Cam kết bồi thường 100% nếu xảy ra hư hỏng do vận chuyển</span>
              </div>
              <div class="flex items-center gap-3">
                <span class="w-8 h-8 rounded-lg bg-white/10 text-brand-gold flex items-center justify-center shrink-0">
                  <i class="fa-solid fa-phone-volume"></i>
                </span>
                <span>Hotline / Zalo trực tiếp: <a href="tel:0345834343" class="font-bold text-brand-gold underline">0345.834.343</a></span>
              </div>
            </div>
          </div>

          <!-- Cột Form Báo Giá chuẩn Flatsome -->
          <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-5 sm:p-6 shadow-xl">
            <form id="quoteForm" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                <input id="qPhone" type="tel" required placeholder="Ví dụ: 0345.834.343" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Chọn dịch vụ</label>
                <select id="qService" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                  <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ</option>
                  <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                  <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                  <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                  <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                  <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Loại xe dự kiến</label>
                <select id="qTruck" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                  <option value="Xe tải 500kg">Xe tải 500kg (Ít đồ / Sinh viên)</option>
                  <option value="Xe tải 1 tấn">Xe tải 1 tấn (Phòng trọ đầy đủ)</option>
                  <option value="Xe tải 1.5 tấn">Xe tải 1.5 tấn (Nhà nhỏ / Chung cư)</option>
                  <option value="Xe tải 2 tấn">Xe tải 2 tấn (Nhà lớn / Văn phòng)</option>
                  <option value="Cần tư vấn loại xe">Cần nhân viên tư vấn loại xe</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Điểm đi (Nhận đồ) *</label>
                <input id="qFrom" type="text" required placeholder="VD: Liên Chiểu, Đà Nẵng" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Điểm đến (Trả đồ) *</label>
                <input id="qTo" type="text" required placeholder="VD: Hải Châu / Sơn Trà, Đà Nẵng" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
              <div class="sm:col-span-2">
                <label class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú đồ đạc &amp; thời gian chuyển</label>
                <textarea id="qNote" rows="2" placeholder="VD: Có tủ lạnh, máy giặt, chuyển vào 8h sáng mai, cần thêm 2 người bốc xếp..." class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
              </div>
              <div class="sm:col-span-2 flex flex-col sm:flex-row items-center justify-between gap-3 pt-1">
                <p class="text-[11px] text-slate-500">
                  <i class="fa-solid fa-lock text-emerald-600 mr-1"></i>Thông tin được bảo mật, báo giá miễn phí 100%.
                </p>
                <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-orange-600 text-white text-xs sm:text-sm font-bold uppercase tracking-wide shadow transition">
                  <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                </button>
              </div>
            </form>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ (3 ẢNH DRIVE) ==================== -->
    <section id="tin-tuc" class="container-98 py-8 sm:py-10">
      <div class="text-center mb-6">
        <h2 class="flatsome-section-title text-base sm:text-xl font-extrabold text-brand-primary uppercase tracking-wide">
          Tin Tức &amp; Kinh Nghiệm Chuyển Trọ
        </h2>
        <p class="text-xs sm:text-sm text-slate-500 mt-1">
          Chia sẻ mẹo đóng gói, tiết kiệm chi phí và hình ảnh vận chuyển thực tế của Hoàng Minh
        </p>
      </div>

      <div id="newsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-5">
        <!-- Render bằng JavaScript với đúng 3 ảnh Google Drive -->
      </div>
    </section>

    <!-- ==================== FANPAGE FACEBOOK & GOOGLE MAP TRÊN TRANG CHỦ ==================== -->
    <section id="lien-he" class="bg-white border-t border-slate-200 py-8 sm:py-10 w-full">
      <div class="container-98">
        <div class="text-center mb-6">
          <h2 class="flatsome-section-title text-base sm:text-xl font-extrabold text-brand-primary uppercase tracking-wide">
            Kết Nối Fanpage &amp; Bản Đồ Chỉ Đường
          </h2>
          <p class="text-xs sm:text-sm text-slate-500 mt-1">
            Trụ sở: 27 Hoà Nam 11 - Phường Liên Chiểu - TP Đà Nẵng | Hotline: 0345.834.343
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">

          <!-- Cột Trái: Đưa Fanpage Facebook ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-slate-50 rounded-xl border border-slate-200 p-4 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2 pb-3 mb-3 border-b border-slate-200">
                <div class="flex items-center gap-2.5 min-w-0">
                  <img
                    src="https://drive.google.com/thumbnail?id=1xubXVHkdYw4NMb2QwjkZRbukxP-eRXp2&sz=w200"
                    data-drive-id="1xubXVHkdYw4NMb2QwjkZRbukxP-eRXp2"
                    alt="Fanpage Vận Tải Hoàng Minh"
                    onerror="handleDriveImageError(this, 'HM')"
                    class="w-10 h-10 rounded-full object-contain bg-white border border-slate-200 shrink-0"
                  />
                  <div class="min-w-0">
                    <h3 class="text-xs sm:text-sm font-bold text-brand-primary truncate">
                      Chuyển Trọ Hoàng Minh - Đà Nẵng
                    </h3>
                    <p class="text-[11px] text-slate-500 truncate">facebook.com/chuyentrohoangminh2020</p>
                  </div>
                </div>
                <a
                  href="https://www.facebook.com/chuyentrohoangminh2020"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="shrink-0 px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-[11px] font-bold transition"
                >
                  <i class="fa-brands fa-facebook mr-1"></i>Theo dõi
                </a>
              </div>

              <!-- Nhúng trực tiếp Facebook Page Plugin -->
              <div class="w-full overflow-hidden rounded-lg bg-white border border-slate-200 flex justify-center">
                <iframe
                  title="Fanpage Vận Tải Hoàng Minh"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fchuyentrohoangminh2020&tabs=timeline&width=420&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  width="100%"
                  height="300"
                  style="border:none;overflow:hidden;max-width:100%;"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>
            </div>

            <div class="mt-3 pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
              <span>Cập nhật hình ảnh chuyến xe thực tế mỗi ngày</span>
              <a href="https://www.facebook.com/chuyentrohoangminh2020" target="_blank" rel="noopener noreferrer" class="font-semibold text-[#1877F2] hover:underline">
                Mở Fanpage <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-0.5"></i>
              </a>
            </div>
          </div>

          <!-- Cột Phải: Đưa Google Map ra ngoài trang chủ -->
          <div class="lg:col-span-7 bg-slate-50 rounded-xl border border-slate-200 p-4 flex flex-col justify-between">
            <div>
              <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-3 border-b border-slate-200">
                <div class="flex items-center gap-2">
                  <i class="fa-solid fa-location-dot text-brand-accent text-base"></i>
                  <h3 class="text-xs sm:text-sm font-bold text-brand-primary">
                    27 Hoà Nam 11 - Phường Liên Chiểu - TP Đà Nẵng
                  </h3>
                </div>
                <a
                  href="https://www.google.com/maps/search/?api=1&query=27+H%C3%B2a+Nam+11,+Li%C3%AAn+Chi%E1%BB%83u,+%C4%90%C3%A0+N%E1%BA%B5ng"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="px-3 py-1.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-bold transition"
                >
                  <i class="fa-solid fa-diamond-turn-right mr-1"></i>Chỉ đường Google Maps
                </a>
              </div>

              <!-- Bản đồ Google Maps nhúng trực tiếp -->
              <div class="w-full h-[300px] rounded-lg overflow-hidden border border-slate-200 bg-slate-200">
                <iframe
                  title="Bản đồ Công ty TNHH TM & DV Vận Tải Hoàng Minh - 27 Hòa Nam 11 Đà Nẵng"
                  src="https://maps.google.com/maps?q=27%20H%C3%B2a%20Nam%2011,%20Li%C3%AAn%20Chi%E1%BB%83u,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>

            <div class="mt-3 pt-3 border-t border-slate-200 grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs text-slate-600">
              <div><i class="fa-solid fa-phone text-brand-accent mr-1.5"></i>Hotline/Zalo: <strong class="text-brand-primary">0345.834.343</strong></div>
              <div><i class="fa-solid fa-globe text-brand-accent mr-1.5"></i>Website: <strong class="text-brand-primary">vantaihoangminh.com</strong></div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-dark text-slate-200 pt-10 pb-20 lg:pb-8 w-full">
    <div class="container-98">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-8 border-b border-white/15">

        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1xubXVHkdYw4NMb2QwjkZRbukxP-eRXp2&sz=w300"
              data-drive-id="1xubXVHkdYw4NMb2QwjkZRbukxP-eRXp2"
              alt="Logo Vận Tải Hoàng Minh"
              onerror="handleDriveImageError(this, 'HOANG MINH')"
              class="h-10 w-auto bg-white rounded-md p-1 object-contain"
            />
            <span class="text-sm font-extrabold text-white uppercase leading-tight">
              CÔNG TY TNHH TM &amp; DV<br />VẬN TẢI HOÀNG MINH
            </span>
          </div>
          <p class="text-xs text-slate-300 leading-relaxed">
            Đơn vị chuyên cho thuê xe tải chở đồ, chuyển trọ sinh viên giá rẻ, chuyển nhà trọn gói A-Z và bốc xếp tháo lắp nội thất uy tín hàng đầu tại TP Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Liên hệ -->
        <div class="space-y-2.5">
          <h4 class="text-xs font-bold uppercase tracking-wider text-brand-gold">Thông Tin Liên Hệ</h4>
          <ul class="space-y-2 text-xs text-slate-300">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-brand-gold mt-0.5"></i>
              <span>27 Hoà Nam 11 - Phường Liên Chiểu - TP Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-brand-gold"></i>
              <a href="tel:0345834343" class="hover:text-white font-semibold">0345.834.343</a>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-brand-gold"></i>
              <span>vantaihoangminh.com</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-brands fa-facebook text-brand-gold"></i>
              <a href="https://www.facebook.com/chuyentrohoangminh2020" target="_blank" rel="noopener noreferrer" class="hover:text-white">fb.com/chuyentrohoangminh2020</a>
            </li>
          </ul>
        </div>

        <!-- Cột 3: Dịch vụ chính -->
        <div class="space-y-2.5">
          <h4 class="text-xs font-bold uppercase tracking-wider text-brand-gold">Danh Mục Dịch Vụ</h4>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#dich-vu" onclick="filterByCategory('thue-xe-tai')" class="hover:text-white transition">• Thuê xe tải chở đồ</a></li>
            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-tron-goi')" class="hover:text-white transition">• Chuyển trọ trọn gói (A-Z)</a></li>
            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-tro-sinh-vien')" class="hover:text-white transition">• Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-nha-chung-cu')" class="hover:text-white transition">• Chuyển nhà / Căn hộ chung cư</a></li>
            <li><a href="#dich-vu" onclick="filterByCategory('chuyen-van-phong')" class="hover:text-white transition">• Chuyển văn phòng nhỏ</a></li>
            <li><a href="#dich-vu" onclick="filterByCategory('boc-xep-thao-lap')" class="hover:text-white transition">• Bốc xếp / Tháo lắp nội thất</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ khách hàng -->
        <div class="space-y-2.5">
          <h4 class="text-xs font-bold uppercase tracking-wider text-brand-gold">Hỗ Trợ Khách Hàng</h4>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#bang-gia" onclick="switchPriceTab('tab-tai-trong')" class="hover:text-white transition">• Bảng giá thuê xe theo tải trọng</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('tab-tron-goi')" class="hover:text-white transition">• Bảng giá gói chuyển trọ trọn gói</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('tab-phu-phi')" class="hover:text-white transition">• Quy định phụ phí minh bạch</a></li>
            <li><a href="#quy-trinh" class="hover:text-white transition">• Quy trình đặt xe &amp; vận chuyển</a></li>
            <li><a href="#bao-gia-nhanh" class="hover:text-white transition">• Yêu cầu báo giá trực tuyến</a></li>
          </ul>
        </div>

      </div>

      <div class="pt-5 text-center text-[11px] sm:text-xs text-slate-400">
        © 2026 CÔNG TY TNHH TM &amp; DV VẬN TẢI HOÀNG MINH (vantaihoangminh.com). Bảo lưu mọi quyền.
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <div class="fixed bottom-3 right-3 sm:bottom-5 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0345834343"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo Vận Tải Hoàng Minh"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg px-3 py-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <span class="font-extrabold text-[11px] tracking-tight bg-white text-[#0068FF] px-1.5 py-0.5 rounded-full leading-none">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/chuyentrohoangminh2020"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Vận Tải Hoàng Minh"
      class="flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg px-3.5 py-2.5 transition"
    >
      <i class="fa-brands fa-facebook-f text-sm w-4 text-center"></i>
      <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a
      href="tel:0345834343"
      aria-label="Gọi Hotline 0345.834.343"
      class="pulse-hotline flex items-center gap-2 bg-brand-accent hover:bg-orange-600 text-white rounded-full shadow-xl px-3.5 py-2.5 sm:px-4 sm:py-3 transition"
    >
      <i class="fa-solid fa-phone-volume text-sm sm:text-base"></i>
      <span class="text-xs sm:text-sm font-extrabold">0345.834.343</span>
    </a>
  </div>

  <!-- ==================== NGĂN KÉO GIỎ HÀNG CHUẨN FLATSOME ==================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-full max-w-sm bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 border-b border-slate-200 bg-brand-primary text-white">
      <h3 class="text-sm font-bold uppercase tracking-wide">
        <i class="fa-solid fa-cart-shopping mr-1.5"></i>Giỏ Dịch Vụ Của Bạn
      </h3>
      <button id="closeCartBtn" type="button" class="w-8 h-8 rounded-full hover:bg-white/20 flex items-center justify-center transition">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>

    <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Render danh sách dịch vụ trong giỏ -->
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm font-bold">
        <span class="text-slate-600">Tạm tính:</span>
        <span id="cartSubtotal" class="text-brand-accent text-base">0đ</span>
      </div>
      <button type="button" onclick="checkoutFromCart()" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-orange-600 text-white text-xs sm:text-sm font-bold uppercase tracking-wide transition">
        Đặt lịch vận chuyển ngay
      </button>
    </div>
  </aside>

  <!-- ==================== MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / THÔNG BÁO ==================== -->
  <div id="appModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-xl w-full max-h-[88vh] overflow-y-auto shadow-2xl relative">
      <button id="closeModalBtn" type="button" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center transition">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="appModalBody" class="p-5 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== TOAST THÔNG BÁO NHANH ==================== -->
  <div id="toastBox" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-lg"></div>

  <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC ==================== -->
  <script>
    /**
     * Hàm dự phòng khi ảnh Google Drive bị chậm hoặc lỗi tải:
     * Bước 1: Chuyển sang link lh3.googleusercontent.com/d/FILE_ID
     * Bước 2: Nếu vẫn lỗi, hiển thị ảnh placeholder đẹp mang màu thương hiệu
     */
    function handleDriveImageError(imgEl, fallbackLabel) {
      const step = parseInt(imgEl.getAttribute('data-err-step') || '0', 10);
      const driveId = imgEl.getAttribute('data-drive-id');

      if (step === 0 && driveId) {
        imgEl.setAttribute('data-err-step', '1');
        imgEl.src = 'https://lh3.googleusercontent.com/d/' + driveId;
      } else {
        imgEl.onerror = null;
        const text = encodeURIComponent(fallbackLabel || 'VAN TAI HOANG MINH');
        imgEl.src = 'https://placehold.co/800x600/0B3B75/FFFFFF?text=' + text;
      }
    }

    /**
     * Định dạng tiền tệ VNĐ
     */
    function formatVND(amount) {
      return Number(amount).toLocaleString('vi-VN') + 'đ';
    }

    /**
     * DỮ LIỆU DỊCH VỤ CHUẨN FLATSOME (Gắn đúng toàn bộ ảnh thực tế từ Google Drive)
     */
    const SERVICES_DATA = [
      {
        id: 'dv-1',
        category: 'thue-xe-tai',
        categoryName: 'Thuê xe tải chở đồ',
        name: 'Thuê xe tải chở đồ 500kg – 1 tấn nội thành Đà Nẵng',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        oldPrice: 350000,
        price: 280000,
        discount: 20,
        unit: 'Chuyến',
        summary: 'Xe tải thùng kín/mui bạt sạch sẽ, chở hàng hóa, đồ đạc nội thành Đà Nẵng nhanh chóng, tài xế nhiệt tình hỗ trợ sắp xếp.',
        highlights: [
          'Đa dạng tải trọng: 500kg, 1 tấn, 1.5 tấn, 2 tấn',
          'Có mặt sau 15 – 30 phút tại Liên Chiểu và các quận Đà Nẵng',
          'Giá trọn gói minh bạch, không thu phí ẩn'
        ]
      },
      {
        id: 'dv-2',
        category: 'chuyen-tro-tron-goi',
        categoryName: 'Chuyển trọ trọn gói (A-Z)',
        name: 'Chuyển trọ trọn gói (A-Z) kèm 2 nhân viên bốc xếp',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        oldPrice: 600000,
        price: 490000,
        discount: 18,
        unit: 'Gói',
        summary: 'Dịch vụ chuyển phòng trọ từ A đến Z: đóng gói, bọc màng chống trầy, bốc xếp lên xe và sắp xếp gọn gàng tại phòng mới.',
        highlights: [
          'Bao gồm xe tải phù hợp + 2 nhân viên bốc xếp khỏe mạnh',
          'Hỗ trợ bọc lót tủ lạnh, máy giặt, đồ điện tử',
          'Đảm bảo an toàn 100% tài sản khách hàng'
        ]
      },
      {
        id: 'dv-3',
        category: 'chuyen-tro-sinh-vien',
        categoryName: 'Chuyển phòng trọ sinh viên',
        name: 'Chuyển phòng trọ sinh viên (Giá rẻ ưu đãi Đà Nẵng)',
        driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
        oldPrice: 300000,
        price: 240000,
        discount: 20,
        unit: 'Gói',
        summary: 'Gói cước siêu tiết kiệm dành riêng cho sinh viên khu vực Hòa Khánh, Liên Chiểu, Bách Khoa, Sư Phạm, Kinh Tế Đà Nẵng.',
        highlights: [
          'Ưu đãi giảm 20% khi xuất trình thẻ sinh viên',
          'Hỗ trợ chở xe máy, bàn học, quạt, vali gọn nhẹ',
          'Phục vụ linh hoạt cả buổi trưa và buổi tối'
        ]
      },
      {
        id: 'dv-4',
        category: 'chuyen-nha-chung-cu',
        categoryName: 'Chuyển nhà / Chung cư',
        name: 'Chuyển nhà nguyên căn / Căn hộ chung cư trọn gói',
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
        oldPrice: 1500000,
        price: 1250000,
        discount: 17,
        unit: 'Gói',
        summary: 'Giải pháp chuyển nhà, căn hộ chung cư chuyên nghiệp. Có đầy đủ xe tải 1.5–2 tấn, xe đẩy thang máy và thợ tháo lắp nội thất.',
        highlights: [
          'Khảo sát và lên phương án vận chuyển miễn phí',
          'Tháo lắp giường tủ, bàn ăn, điều hòa, máy giặt',
          'Cung cấp thùng carton, băng keo, xốp nổ bảo vệ'
        ]
      },
      {
        id: 'dv-5',
        category: 'chuyen-van-phong',
        categoryName: 'Chuyển văn phòng nhỏ',
        name: 'Chuyển văn phòng nhỏ, cửa hàng trọn gói trong ngày',
        driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
        oldPrice: 1800000,
        price: 1490000,
        discount: 17,
        unit: 'Gói',
        summary: 'Nhận di dời bàn ghế làm việc, máy tính, tủ hồ sơ, thiết bị văn phòng nhanh gọn ngoài giờ hành chính hoặc cuối tuần.',
        highlights: [
          'Đóng gói phân loại hồ sơ, thiết bị IT khoa học',
          'Thi công nhanh gọn, không gián đoạn công việc',
          'Có hợp đồng vận chuyển và hóa đơn VAT công ty'
        ]
      },
      {
        id: 'dv-6',
        category: 'boc-xep-thao-lap',
        categoryName: 'Bốc xếp / Tháo lắp nội thất',
        name: 'Dịch vụ bốc xếp hàng hóa / Tháo lắp nội thất chuyên nghiệp',
        driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
        oldPrice: 400000,
        price: 320000,
        discount: 20,
        unit: 'Ca',
        summary: 'Cung cấp đội ngũ nhân công bốc xếp lên lầu, xuống container, tháo lắp giường tủ gỗ, máy lạnh, máy giặt tận nơi tại Đà Nẵng.',
        highlights: [
          'Nhân công kinh nghiệm, cẩn thận, trung thực',
          'Đầy đủ dụng cụ máy khoan, tua-vít, dây chằng, xe đẩy',
          'Nhận làm lẻ theo giờ hoặc trọn gói theo hạng mục'
        ]
      },
      {
        id: 'dv-7',
        category: 'thue-xe-tai',
        categoryName: 'Thuê xe tải chở đồ',
        name: 'Thuê xe tải 1.5 tấn – 2 tấn chở hàng đi tỉnh lân cận',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        oldPrice: 850000,
        price: 720000,
        discount: 15,
        unit: 'Chuyến',
        summary: 'Chở hàng nguyên chuyến từ Đà Nẵng đi Hội An, Điện Bàn, Tam Kỳ, Huế, Quảng Ngãi với giá cước đường dài tiết kiệm.',
        highlights: [
          'Thùng xe kín chống mưa nắng tuyệt đối',
          'Giao nhận hàng tận nơi đúng tiến độ cam kết',
          'Hỗ trợ bốc xếp hai đầu theo yêu cầu'
        ]
      },
      {
        id: 'dv-8',
        category: 'chuyen-tro-tron-goi',
        categoryName: 'Chuyển trọ trọn gói (A-Z)',
        name: 'Combo chuyển trọ gia đình xe 1.5 tấn + tháo lắp cơ bản',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        oldPrice: 950000,
        price: 790000,
        discount: 17,
        unit: 'Combo',
        summary: 'Phù hợp phòng trọ lớn hoặc hộ gia đình nhỏ có nhiều đồ gia dụng, tủ quần áo, nệm lớn cần tháo lắp và bưng bê trọn gói.',
        highlights: [
          'Xe tải 1.5 tấn rộng rãi chở hết chỉ trong 1 chuyến',
          'Miễn phí tháo lắp giường sắt/tủ vải cơ bản',
          'Báo giá cố định 1 lần, không phát sinh'
        ]
      }
    ];

    /**
     * DỮ LIỆU 3 BÀI VIẾT TIN TỨC (Gắn đúng 3 ảnh Google Drive người dùng cung cấp)
     */
    const NEWS_DATA = [
      {
        id: 'news-1',
        date: '28/12/2026',
        title: 'Kinh nghiệm chuyển phòng trọ sinh viên Đà Nẵng tiết kiệm & nhanh gọn',
        driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
        excerpt: 'Hướng dẫn cách phân loại đồ đạc, đóng gói thùng carton và chọn tải trọng xe phù hợp để chuyển trọ chỉ trong 1 chuyến duy nhất.',
        content: 'Để tiết kiệm tối đa chi phí khi chuyển phòng trọ tại Đà Nẵng, các bạn sinh viên nên thanh lý trước những đồ không còn sử dụng, gom quần áo vào túi lớn và đặt lịch xe tải trước 1 ngày. Vận Tải Hoàng Minh luôn có gói xe tải 500kg – 1 tấn với mức giá ưu đãi giảm 20% cho sinh viên khu vực Liên Chiểu, Hòa Khánh và toàn thành phố.'
      },
      {
        id: 'news-2',
        date: '22/12/2026',
        title: 'Cách chọn xe tải 500kg, 1 tấn, 1.5 tấn hay 2 tấn khi chuyển nhà?',
        driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
        excerpt: 'Chọn đúng tải trọng xe tải giúp bạn tránh phải chạy 2 chuyến tốn kém hoặc thuê xe quá lớn khó di chuyển vào kiệt hẻm Đà Nẵng.',
        content: 'Nếu bạn chỉ chuyển phòng trọ ít đồ (không có tủ lạnh, máy giặt), xe tải 500kg là lựa chọn tối ưu. Với phòng trọ có đầy đủ tủ lạnh, máy giặt, nệm và tủ quần áo, hãy chọn xe tải 1 tấn hoặc 1.5 tấn. Đối với căn hộ chung cư hoặc văn phòng nhỏ, xe tải 2 tấn thùng dài 4.3m sẽ giúp vận chuyển toàn bộ nội thất an toàn chỉ trong 1 lượt.'
      },
      {
        id: 'news-3',
        date: '15/12/2026',
        title: 'Lưu ý bảo vệ tủ lạnh, máy giặt và nội thất gỗ khi tháo lắp vận chuyển',
        driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
        excerpt: 'Những bước quan trọng trước khi di dời thiết bị điện lạnh và nội thất để tránh trầy xước, hỏng block máy và rơi mất ốc vít.',
        content: 'Trước khi chuyển nhà khoảng 4 – 6 tiếng, bạn nên rút điện và xả sạch nước trong tủ lạnh, máy giặt. Khi vận chuyển tủ lạnh cần đặt đứng, cố định dây chằng chắc chắn và sau khi tới nhà mới nên chờ 2 – 3 tiếng mới cắm điện lại. Đội ngũ bốc xếp & tháo lắp của Vận Tải Hoàng Minh luôn trang bị màng PE, chăn dạ và dụng cụ chuyên dụng để bảo vệ tài sản của bạn an toàn tuyệt đối.'
      }
    ];

    // Trạng thái ứng dụng
    let activeCategory = 'all';
    let searchKeyword = '';
    let cart = [];

    /**
     * Render lưới dịch vụ chuẩn Flatsome
     */
    function renderServices() {
      const grid = document.getElementById('servicesGrid');
      const emptyBox = document.getElementById('emptySearchBox');
      if (!grid) return;

      const filtered = SERVICES_DATA.filter((item) => {
        const matchCat = activeCategory === 'all' || item.category === activeCategory;
        const kw = searchKeyword.trim().toLowerCase();
        const matchKw = !kw ||
          item.name.toLowerCase().includes(kw) ||
          item.categoryName.toLowerCase().includes(kw) ||
          item.summary.toLowerCase().includes(kw);
        return matchCat && matchKw;
      });

      if (filtered.length === 0) {
        grid.innerHTML = '';
        emptyBox.classList.remove('hidden');
        return;
      }

      emptyBox.classList.add('hidden');

      grid.innerHTML = filtered.map((item) => `
        <article class="bg-white rounded-xl border border-slate-200 hover:border-brand-primary/50 hover:shadow-md transition overflow-hidden flex flex-col justify-between group">
          <div>
            <!-- Khung ảnh sản phẩm + Huy hiệu % giảm giá góc trái bên trên chuẩn Flatsome -->
            <div onclick="openServiceDetail('${item.id}')" class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100 cursor-pointer">
              <span class="flatsome-sale-badge">-${item.discount}%</span>
              <img
                src="https://drive.google.com/thumbnail?id=${item.driveId}&sz=w800"
                data-drive-id="${item.driveId}"
                alt="${item.name}"
                onerror="handleDriveImageError(this, '${item.categoryName}')"
                loading="lazy"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              />
            </div>

            <!-- Thông tin tên sản phẩm chữ nhỏ chuẩn Flatsome (không tràn, không mất chữ) -->
            <div class="p-2.5 sm:p-3.5">
              <p class="text-[10px] font-semibold uppercase tracking-wider text-slate-400 mb-1 truncate">
                ${item.categoryName}
              </p>
              <h3
                onclick="openServiceDetail('${item.id}')"
                class="text-[12px] sm:text-[13px] font-semibold text-slate-800 group-hover:text-brand-primary leading-snug cursor-pointer break-words min-h-[34px] sm:min-h-[38px]"
              >
                ${item.name}
              </h3>

              <!-- Giá gốc gạch ngang & giá khuyến mãi chuẩn Flatsome -->
              <div class="mt-2 flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                <span class="text-[11px] sm:text-[12px] text-slate-400 line-through">
                  ${formatVND(item.oldPrice)}
                </span>
                <span class="text-[13px] sm:text-[14px] font-extrabold text-brand-accent">
                  ${formatVND(item.price)}
                </span>
              </div>
            </div>
          </div>

          <!-- Nút thêm vào giỏ / đặt dịch vụ gọn gàng -->
          <div class="px-2.5 pb-2.5 sm:px-3.5 sm:pb-3.5 pt-0">
            <button
              type="button"
              onclick="addToCart('${item.id}')"
              class="w-full py-1.5 sm:py-2 px-2 rounded-lg bg-brand-light hover:bg-brand-primary text-brand-primary hover:text-white text-[11px] sm:text-[12px] font-bold transition flex items-center justify-center gap-1.5"
            >
              <i class="fa-solid fa-cart-plus text-[11px]"></i>
              <span>Thêm vào giỏ</span>
            </button>
          </div>
        </article>
      `).join('');
    }

    /**
     * Render 3 bài viết Tin tức trang chủ
     */
    function renderNews() {
      const newsGrid = document.getElementById('newsGrid');
      if (!newsGrid) return;

      newsGrid.innerHTML = NEWS_DATA.map((post) => `
        <article onclick="openNewsDetail('${post.id}')" class="bg-white rounded-xl border border-slate-200 hover:shadow-md transition overflow-hidden cursor-pointer flex flex-col justify-between group">
          <div>
            <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=${post.driveId}&sz=w800"
                data-drive-id="${post.driveId}"
                alt="${post.title}"
                onerror="handleDriveImageError(this, 'TIN TUC HOANG MINH')"
                loading="lazy"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              />
            </div>
            <div class="p-4">
              <div class="text-[11px] text-slate-400 font-medium mb-1.5">
                <i class="fa-regular fa-calendar mr-1"></i>${post.date}
              </div>
              <h3 class="text-[13px] sm:text-[14px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug">
                ${post.title}
              </h3>
              <p class="text-xs text-slate-600 mt-2 leading-relaxed">
                ${post.excerpt}
              </p>
            </div>
          </div>
          <div class="px-4 pb-4">
            <span class="inline-flex items-center text-xs font-bold text-brand-primary group-hover:text-brand-accent transition">
              Đọc chi tiết <i class="fa-solid fa-arrow-right text-[10px] ml-1.5"></i>
            </span>
          </div>
        </article>
      `).join('');
    }

    /**
     * Lọc theo danh mục dịch vụ
     */
    function filterByCategory(cat) {
      activeCategory = cat;
      document.querySelectorAll('.cat-pill').forEach((btn) => {
        const isMatch = btn.getAttribute('data-cat') === cat;
        if (isMatch) {
          btn.classList.add('bg-brand-primary', 'text-white', 'border-brand-primary');
          btn.classList.remove('bg-white', 'text-slate-700', 'border-slate-200');
        } else {
          btn.classList.remove('bg-brand-primary', 'text-white', 'border-brand-primary');
          btn.classList.add('bg-white', 'text-slate-700', 'border-slate-200');
        }
      });
      renderServices();
    }

    function resetSearch() {
      searchKeyword = '';
      activeCategory = 'all';
      const input = document.getElementById('headerSearchInput');
      if (input) input.value = '';
      filterByCategory('all');
    }

    /**
     * Chuyển Tab Bảng giá
     */
    function switchPriceTab(tabId) {
      document.querySelectorAll('.price-tab-panel').forEach((panel) => {
        panel.classList.toggle('hidden', panel.id !== tabId);
      });
      document.querySelectorAll('.price-tab-btn').forEach((btn) => {
        const isMatch = btn.getAttribute('data-price-tab') === tabId;
        if (isMatch) {
          btn.classList.add('bg-brand-primary', 'text-white');
          btn.classList.remove('bg-slate-100', 'text-slate-700');
        } else {
          btn.classList.remove('bg-brand-primary', 'text-white');
          btn.classList.add('bg-slate-100', 'text-slate-700');
        }
      });
    }

    /**
     * Chọn nhanh dịch vụ & xe tải đưa xuống Form Báo Giá
     */
    function selectQuoteService(serviceName, truckType) {
      const sSelect = document.getElementById('qService');
      const tSelect = document.getElementById('qTruck');
      if (sSelect) sSelect.value = serviceName;
      if (tSelect && truckType) tSelect.value = truckType;
      const section = document.getElementById('bao-gia-nhanh');
      if (section) section.scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chọn "' + serviceName + '". Mời bạn điền lộ trình!');
    }

    /**
     * Mở/đóng Dropdown menu trên máy tính khi click
     */
    function toggleDesktopDropdown(btn) {
      const parent = btn.closest('.nav-dropdown-parent');
      if (!parent) return;
      const wasOpen = parent.classList.contains('is-open');
      document.querySelectorAll('.nav-dropdown-parent').forEach((el) => el.classList.remove('is-open'));
      if (!wasOpen) parent.classList.add('is-open');
    }

    /**
     * Xử lý menu Mobile Dropdown
     */
    function toggleMobileMenu() {
      const nav = document.getElementById('mobileDropdownNav');
      const icon = document.getElementById('mobileQuickChevron');
      if (!nav) return;
      nav.classList.toggle('hidden');
      if (icon) icon.classList.toggle('rotate-180');
    }

    function closeMobileMenu() {
      const nav = document.getElementById('mobileDropdownNav');
      const icon = document.getElementById('mobileQuickChevron');
      if (nav) nav.classList.add('hidden');
      if (icon) icon.classList.remove('rotate-180');
    }

    function toggleMobileSubmenu(listId, iconId) {
      const list = document.getElementById(listId);
      const icon = document.getElementById(iconId);
      if (list) list.classList.toggle('hidden');
      if (icon) icon.classList.toggle('rotate-180');
    }

    /**
     * SLIDER 2 BANNER TỰ TRƯỢT SANG PHẢI MỖI 3 GIÂY
     */
    let currentSlide = 0;
    let sliderTimer = null;
    const totalSlides = 2;

    function updateSlidePositions(directionRight = true) {
      const slides = document.querySelectorAll('.hero-slide-item');
      const dots = document.querySelectorAll('.slider-dot');

      slides.forEach((slide, idx) => {
        if (idx === currentSlide) {
          slide.style.transform = 'translateX(0%)';
          slide.style.opacity = '1';
          slide.style.zIndex = '10';
        } else {
          // Trượt mượt sang phải khi chuyển slide
          slide.style.transform = directionRight ? 'translateX(100%)' : 'translateX(-100%)';
          slide.style.opacity = '0';
          slide.style.zIndex = '1';
        }
      });

      dots.forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.add('w-6', 'bg-brand-gold');
          dot.classList.remove('w-2.5', 'bg-white/50');
        } else {
          dot.classList.remove('w-6', 'bg-brand-gold');
          dot.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function nextSlide() {
      currentSlide = (currentSlide + 1) % totalSlides;
      updateSlidePositions(true);
    }

    function prevSlide() {
      currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
      updateSlidePositions(false);
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSlidePositions(true);
      restartSliderInterval();
    }

    function startSliderInterval() {
      clearInterval(sliderTimer);
      sliderTimer = setInterval(nextSlide, 3000); // Tự động trượt sau mỗi 3 giây
    }

    function restartSliderInterval() {
      startSliderInterval();
    }

    /**
     * GIỎ DỊCH VỤ (CART DRAWER FLATSOME)
     */
    function addToCart(serviceId) {
      const item = SERVICES_DATA.find((s) => s.id === serviceId);
      if (!item) return;

      const existing = cart.find((c) => c.id === serviceId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      renderCart();
      showToast('Đã thêm "' + item.name + '" vào giỏ dịch vụ');
    }

    function updateCartQty(serviceId, delta) {
      const target = cart.find((c) => c.id === serviceId);
      if (!target) return;
      target.qty += delta;
      if (target.qty <= 0) {
        cart = cart.filter((c) => c.id !== serviceId);
      }
      renderCart();
    }

    function renderCart() {
      const container = document.getElementById('cartItemsContainer');
      const countBadge = document.getElementById('cartCountBadge');
      const headerTotal = document.getElementById('headerCartTotal');
      const subtotalEl = document.getElementById('cartSubtotal');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalMoney = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

      if (countBadge) countBadge.textContent = totalQty;
      if (headerTotal) headerTotal.textContent = formatVND(totalMoney);
      if (subtotalEl) subtotalEl.textContent = formatVND(totalMoney);

      if (!container) return;

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-12 text-slate-400">
            <i class="fa-solid fa-truck-ramp-box text-3xl mb-2"></i>
            <p class="text-xs sm:text-sm font-medium">Chưa có dịch vụ nào trong giỏ.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map((item) => `
        <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="https://drive.google.com/thumbnail?id=${item.driveId}&sz=w200"
            data-drive-id="${item.driveId}"
            alt="${item.name}"
            onerror="handleDriveImageError(this, 'DV')"
            class="w-16 h-14 rounded-md object-cover shrink-0 bg-slate-100"
          />
          <div class="flex-1 min-w-0">
            <h4 class="text-xs font-semibold text-slate-800 leading-snug">${item.name}</h4>
            <p class="text-xs font-bold text-brand-accent mt-1">${formatVND(item.price)} / ${item.unit}</p>
            <div class="flex items-center gap-2 mt-2">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cartOverlay').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCart() {
      document.getElementById('cartOverlay').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 dịch vụ trước khi đặt lịch!');
        return;
      }
      const summaryText = cart.map((i) => i.name + ' (x' + i.qty + ')').join(', ');
      const noteEl = document.getElementById('qNote');
      if (noteEl) noteEl.value = 'Đặt từ giỏ dịch vụ: ' + summaryText;
      closeCart();
      document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chuyển danh sách dịch vụ xuống form đặt xe!');
    }

    /**
     * MODAL CHI TIẾT DỊCH VỤ & BÀI VIẾT (Không dùng alert)
     */
    function openModal(htmlContent) {
      const modal = document.getElementById('appModal');
      const body = document.getElementById('appModalBody');
      if (!modal || !body) return;
      body.innerHTML = htmlContent;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeModal() {
      const modal = document.getElementById('appModal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openServiceDetail(serviceId) {
      const item = SERVICES_DATA.find((s) => s.id === serviceId);
      if (!item) return;

      openModal(`
        <div class="space-y-4">
          <div class="relative aspect-[16/10] rounded-xl overflow-hidden bg-slate-100">
            <span class="flatsome-sale-badge">-${item.discount}%</span>
            <img
              src="https://drive.google.com/thumbnail?id=${item.driveId}&sz=w1000"
              data-drive-id="${item.driveId}"
              alt="${item.name}"
              onerror="handleDriveImageError(this, '${item.categoryName}')"
              class="w-full h-full object-cover"
            />
          </div>
          <div>
            <p class="text-[11px] font-bold uppercase text-brand-primary">${item.categoryName}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-800 mt-0.5">${item.name}</h3>
            <div class="mt-2 flex items-baseline gap-2.5">
              <span class="text-sm text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
              <span class="text-xl font-extrabold text-brand-accent">${formatVND(item.price)}</span>
              <span class="text-xs text-slate-500">/ ${item.unit}</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 mt-3 leading-relaxed">${item.summary}</p>
            <ul class="mt-3 space-y-1.5 text-xs sm:text-sm text-slate-700">
              ${item.highlights.map((h) => `<li><i class="fa-solid fa-circle-check text-emerald-600 mr-2"></i>${h}</li>`).join('')}
            </ul>
          </div>
          <div class="flex flex-wrap gap-2.5 pt-2">
            <button type="button" onclick="addToCart('${item.id}'); closeModal(); openCart();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold transition">
              <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
            </button>
            <a href="tel:0345834343" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-accent hover:bg-orange-600 text-white text-xs sm:text-sm font-bold text-center transition">
              <i class="fa-solid fa-phone mr-1.5"></i>Gọi 0345.834.343
            </a>
          </div>
        </div>
      `);
    }

    function openNewsDetail(newsId) {
      const post = NEWS_DATA.find((n) => n.id === newsId);
      if (!post) return;

      openModal(`
        <div class="space-y-4">
          <div class="aspect-[16/10] rounded-xl overflow-hidden bg-slate-100">
            <img
              src="https://drive.google.com/thumbnail?id=${post.driveId}&sz=w1000"
              data-drive-id="${post.driveId}"
              alt="${post.title}"
              onerror="handleDriveImageError(this, 'TIN TUC')"
              class="w-full h-full object-cover"
            />
          </div>
          <div>
            <p class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • Vận Tải Hoàng Minh</p>
            <h3 class="text-base sm:text-lg font-extrabold text-brand-primary mt-1">${post.title}</h3>
            <p class="text-xs sm:text-sm text-slate-700 mt-3 leading-relaxed">${post.content}</p>
          </div>
          <div class="pt-2 border-t border-slate-100 flex justify-end">
            <button type="button" onclick="closeModal(); document.getElementById('bao-gia-nhanh').scrollIntoView({behavior:'smooth'});" class="px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-bold">
              Nhận tư vấn &amp; báo giá ngay
            </button>
          </div>
        </div>
      `);
    }

    /**
     * Toast thông báo mượt
     */
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      if (!box) return;
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2600);
    }

    /**
     * KHỞI TẠO SỰ KIỆN KHI TRANG TẢI XONG
     */
    window.addEventListener('DOMContentLoaded', () => {
      try {
        renderServices();
        renderNews();
        renderCart();
        updateSlidePositions(true);
        startSliderInterval();

        // Điều khiển Banner
        document.getElementById('nextSlideBtn').addEventListener('click', () => {
          nextSlide();
          restartSliderInterval();
        });
        document.getElementById('prevSlideBtn').addEventListener('click', () => {
          prevSlide();
          restartSliderInterval();
        });

        const sliderEl = document.getElementById('heroSlider');
        sliderEl.addEventListener('mouseenter', () => clearInterval(sliderTimer));
        sliderEl.addEventListener('mouseleave', () => startSliderInterval());

        // Hỗ trợ vuốt cảm ứng Banner trên điện thoại
        let touchStartX = 0;
        sliderEl.addEventListener('touchstart', (e) => {
          touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        sliderEl.addEventListener('touchend', (e) => {
          const diff = e.changedTouches[0].screenX - touchStartX;
          if (Math.abs(diff) > 40) {
            if (diff > 0) nextSlide();
            else prevSlide();
            restartSliderInterval();
          }
        }, { passive: true });

        // Nút mở menu điện thoại
        document.getElementById('mobileMenuBtn').addEventListener('click', toggleMobileMenu);
        document.getElementById('mobileQuickBarToggle').addEventListener('click', toggleMobileMenu);

        // Đóng dropdown desktop khi bấm ra ngoài
        document.addEventListener('click', (e) => {
          if (!e.target.closest('.nav-dropdown-parent')) {
            document.querySelectorAll('.nav-dropdown-parent').forEach((el) => el.classList.remove('is-open'));
          }
        });

        // Tìm kiếm trên header
        const searchForm = document.getElementById('headerSearchForm');
        const searchInput = document.getElementById('headerSearchInput');
        searchForm.addEventListener('submit', (e) => {
          e.preventDefault();
          searchKeyword = searchInput.value;
          activeCategory = 'all';
          filterByCategory('all');
          document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
        });
        searchInput.addEventListener('input', (e) => {
          searchKeyword = e.target.value;
          renderServices();
        });

        // Giỏ hàng
        document.getElementById('openCartBtn').addEventListener('click', openCart);
        document.getElementById('closeCartBtn').addEventListener('click', closeCart);
        document.getElementById('cartOverlay').addEventListener('click', closeCart);

        // Modal
        document.getElementById('closeModalBtn').addEventListener('click', closeModal);
        document.getElementById('appModal').addEventListener('click', (e) => {
          if (e.target.id === 'appModal') closeModal();
        });

        // Form Yêu cầu báo giá
        document.getElementById('quoteForm').addEventListener('submit', (e) => {
          e.preventDefault();
          const name = document.getElementById('qName').value.trim();
          const phone = document.getElementById('qPhone').value.trim();
          const service = document.getElementById('qService').value;
          const truck = document.getElementById('qTruck').value;
          const from = document.getElementById('qFrom').value.trim();
          const to = document.getElementById('qTo').value.trim();

          openModal(`
            <div class="text-center space-y-3 py-2">
              <div class="w-14 h-14 mx-auto rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-2xl">
                <i class="fa-solid fa-circle-check"></i>
              </div>
              <h3 class="text-lg font-extrabold text-brand-primary">Đã Nhận Yêu Cầu Báo Giá!</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Cảm ơn <strong>${name}</strong>. Vận Tải Hoàng Minh đã ghi nhận yêu cầu <strong>${service}</strong> (${truck}) từ <strong>${from}</strong> đến <strong>${to}</strong>.
              </p>
              <p class="text-xs text-slate-500">
                Nhân viên điều phối sẽ liên hệ qua SĐT <strong>${phone}</strong> trong vòng 5 phút. Cần gấp vui lòng gọi trực tiếp <strong>0345.834.343</strong>.
              </p>
              <div class="pt-2 flex justify-center gap-2.5">
                <a href="tel:0345834343" class="px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-bold">
                  Gọi ngay 0345.834.343
                </a>
                <button type="button" onclick="closeModal()" class="px-4 py-2 rounded-lg bg-slate-200 text-slate-700 text-xs font-bold">
                  Đóng
                </button>
              </div>
            </div>
          `);

          e.target.reset();
        });
      } catch (err) {
        console.error('Lỗi khởi tạo giao diện:', err);
      }
    });
  </script>
</body>
</html>

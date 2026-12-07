<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Phòng Khám Đa Khoa Annora Clinic | annoraclinic.com</title>
    <meta name="description" content="Phòng Khám Đa Khoa Annora Clinic - 337 Minh Mạng, Phường Ngũ Hành Sơn, Tp.Đà Nẵng. Chăm sóc sức khỏe toàn diện: Nội tổng quát, Nhi, Y học cổ truyền, Phục hồi chức năng, Cấp cứu, Chẩn đoán hình ảnh & Xét nghiệm.">

    <!-- Thumbnail / Open Graph khi chia sẻ link trang web (sử dụng logo Annora Clinic) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://annoraclinic.com/">
    <meta property="og:site_name" content="Phòng Khám Đa Khoa Annora Clinic">
    <meta property="og:title" content="Phòng Khám Đa Khoa Annora Clinic | 337 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng">
    <meta property="og:description" content="Chăm sóc sức khỏe chuẩn y khoa: Khám chữa bệnh lâm sàng, Siêu âm, X-quang, Xét nghiệm và Gói khám tổng quát. Hotline: 0707.180.294">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O&sz=w1000">
    <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O&sz=w1000">
    <meta property="og:image:alt" content="Logo Phòng Khám Đa Khoa Annora Clinic">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Phòng Khám Đa Khoa Annora Clinic">
    <meta name="twitter:description" content="337 Minh Mạng, Phường Ngũ Hành Sơn, Tp.Đà Nẵng - Hotline: 0707.180.294">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O&sz=w256">

    <!-- Google Font: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        annora: {
                            50: '#F1F9F9',
                            100: '#DCF1F2',
                            200: '#B8E2E4',
                            500: '#0E8388',
                            600: '#0B6E73',
                            700: '#08565A',
                            800: '#063F42',
                            gold: '#C49A45'
                        }
                    }
                }
            }
        }
    </script>

    <!-- Custom CSS tối ưu chuẩn Flatsome, không tràn viền, khung 98% trên máy tính -->
    <style>
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            scroll-behavior: smooth;
            margin: 0;
            padding: 0;
            background-color: #ffffff;
            color: #1e293b;
        }

        /* Khung Flatsome rộng 98% trên máy tính, tối ưu gọn trên điện thoại */
        .flatsome-wrap {
            width: 96%;
            max-width: 96%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .flatsome-wrap {
                width: 98%;
                max-width: 98%;
            }
        }

        /* Đảm bảo danh mục trên máy tính luôn nằm gọn 1 hàng, không xuống dòng tên danh mục */
        .desktop-nav-item {
            white-space: nowrap;
            flex-shrink: 0;
        }

        /* Dropdown menu chuẩn Flatsome */
        .nav-dropdown-group .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-dropdown-group:hover .nav-dropdown-menu,
        .nav-dropdown-group:focus-within .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Banner slider mượt mà */
        .banner-slide {
            transition: opacity 0.65s ease-in-out;
        }

        /* Hiệu ứng gợn sóng nhẹ cho nút liên hệ nổi bật */
        @keyframes zaloPulse {
            0% { box-shadow: 0 0 0 0 rgba(0, 104, 255, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(0, 104, 255, 0); }
            100% { box-shadow: 0 0 0 0 rgba(0, 104, 255, 0); }
        }
        .btn-pulse-zalo {
            animation: zaloPulse 2.1s infinite;
        }
        @keyframes fbPulse {
            0% { box-shadow: 0 0 0 0 rgba(24, 119, 242, 0.5); }
            70% { box-shadow: 0 0 0 11px rgba(24, 119, 242, 0); }
            100% { box-shadow: 0 0 0 0 rgba(24, 119, 242, 0); }
        }
        .btn-pulse-fb {
            animation: fbPulse 2.4s infinite;
        }
        @keyframes hotlinePulse {
            0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.6); }
            70% { box-shadow: 0 0 0 14px rgba(220, 38, 38, 0); }
            100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
        }
        .btn-pulse-red {
            animation: hotlinePulse 1.8s infinite;
        }
        @keyframes phoneRing {
            0%, 100% { transform: rotate(0deg) scale(1); }
            10%, 30% { transform: rotate(-14deg) scale(1.08); }
            20%, 40% { transform: rotate(14deg) scale(1.08); }
            50% { transform: rotate(0deg) scale(1); }
        }
        .icon-phone-ring {
            animation: phoneRing 1.8s ease-in-out infinite;
        }

        /* Tránh chữ bị tràn trong card trên mobile 2 cột */
        .card-title-safe {
            word-break: break-word;
            overflow-wrap: break-word;
            hyphens: auto;
        }

        /* Tiêu đề mục kiểu Flatsome Section Title */
        .flatsome-section-title {
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }
        .flatsome-section-title::after {
            content: '';
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            bottom: 0;
            width: 56px;
            height: 3px;
            border-radius: 9999px;
            background-color: #0E8388;
        }
    </style>
</head>
<body class="font-sans antialiased bg-white text-slate-800">

    <!-- ===================================================================== -->
    <!-- HEADER FLATSOME: HÀNG TRÊN (LOGO GỌN + TÌM KIẾM), HÀNG DƯỚI (DANH MỤC) -->
    <!-- Không có thanh chỉnh sửa UXBuilder, không đặt nút Gọi ngay gây tràn viền -->
    <!-- ===================================================================== -->
    <header id="site-header" class="sticky top-0 z-40 w-full bg-white border-b border-slate-200 shadow-sm">
        <!-- Hàng trên: Logo chỉnh gọn nhỏ lại + Thanh tìm kiếm -->
        <div class="w-full bg-white border-b border-slate-100">
            <div class="flatsome-wrap py-2.5 flex items-center justify-between gap-3">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobile-menu-open" type="button" aria-label="Mở danh mục" class="lg:hidden inline-flex items-center justify-center p-2 rounded-lg text-annora-700 hover:bg-annora-50 border border-slate-200 flex-shrink-0">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo thu gọn tinh tế + Tên thương hiệu -->
                <a href="#trang-chu" class="flex items-center gap-2.5 min-w-0 flex-shrink-0 group">
                    <img
                        src="https://drive.google.com/thumbnail?id=1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O&sz=w400"
                        alt="Logo Phòng Khám Đa Khoa Annora Clinic"
                        data-drive-id="1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O"
                        onerror="handleDriveError(this, 'ANNORA')"
                        class="h-9 sm:h-10 lg:h-11 w-auto max-w-[125px] object-contain rounded-md"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm lg:text-base font-bold text-annora-700 tracking-tight group-hover:text-annora-500 transition">ANNORA CLINIC</span>
                        <span class="text-[11px] text-slate-500 font-medium">Phòng Khám Đa Khoa • annoraclinic.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm + nút tìm kiếm đặt gọn ở hàng trên -->
                <div class="relative flex-1 max-w-xs sm:max-w-md lg:max-w-lg ml-auto">
                    <form id="header-search-form" class="flex items-center w-full bg-slate-50 border border-slate-200 rounded-full overflow-hidden focus-within:border-annora-500 focus-within:bg-white focus-within:ring-2 focus-within:ring-annora-100 transition">
                        <input
                            id="header-search-input"
                            type="text"
                            placeholder="Tìm chuyên khoa, gói khám, bài viết..."
                            autocomplete="off"
                            class="w-full bg-transparent px-3.5 py-2 text-xs sm:text-sm text-slate-700 placeholder-slate-400 focus:outline-none min-w-0"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="flex-shrink-0 bg-annora-600 hover:bg-annora-700 text-white px-3.5 py-2 text-xs sm:text-sm font-medium inline-flex items-center gap-1.5 transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M10.5 18a7.5 7.5 0 100-15 7.5 7.5 0 000 15z"/>
                            </svg>
                            <span class="hidden sm:inline">Tìm</span>
                        </button>
                    </form>
                    <!-- Hộp gợi ý kết quả tìm kiếm -->
                    <div id="search-results-box" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-72 overflow-y-auto divide-y divide-slate-100"></div>
                </div>
            </div>
        </div>

        <!-- Hàng dưới: Thanh danh mục trên máy tính (chữ nhỏ gọn, viết liền 1 hàng, không xuống dòng) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block w-full bg-annora-700 text-white">
            <div class="flatsome-wrap">
                <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-2 py-0 text-[12.5px] xl:text-[13px] font-medium tracking-tight">
                    <!-- 1. Trang chủ -->
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 hover:bg-annora-600 transition rounded-sm">Trang chủ</a>
                    </li>

                    <!-- 2. Giới thiệu -->
                    <li class="desktop-nav-item relative nav-dropdown-group">
                        <a href="#gioi-thieu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 hover:bg-annora-600 transition rounded-sm">
                            <span>Giới thiệu</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-slate-700 shadow-xl rounded-b-xl border border-slate-100 py-2 z-50">
                            <a href="#ve-annora" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Về Annora Clinic (Tầm nhìn, sứ mệnh, giá trị cốt lõi)</a>
                            <a href="#doi-ngu-bac-si" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Đội ngũ Bác sĩ &amp; Chuyên gia</a>
                            <a href="#co-so-vat-chat" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Cơ sở vật chất &amp; Trang thiết bị</a>
                            <a href="#chung-nhan-bao-hiem" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Chứng nhận &amp; Đối tác bảo hiểm</a>
                        </div>
                    </li>

                    <!-- 3. Chuyên khoa -->
                    <li class="desktop-nav-item relative nav-dropdown-group">
                        <a href="#chuyen-khoa" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 hover:bg-annora-600 transition rounded-sm">
                            <span>Chuyên khoa</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-[520px] bg-white text-slate-700 shadow-xl rounded-b-xl border border-slate-100 p-4 z-50 grid grid-cols-2 gap-4">
                            <div>
                                <p class="text-xs font-bold uppercase tracking-wider text-annora-700 pb-1.5 mb-1.5 border-b border-annora-100">Khám &amp; Điều trị lâm sàng</p>
                                <a href="#khoa-noi" class="block py-1.5 text-[13px] hover:text-annora-600 whitespace-normal">Khoa Nội tổng quát</a>
                                <a href="#khoa-nhi" class="block py-1.5 text-[13px] hover:text-annora-600 whitespace-normal">Khoa Nhi</a>
                                <a href="#y-hoc-co-truyen" class="block py-1.5 text-[13px] hover:text-annora-600 whitespace-normal">Y học cổ truyền</a>
                                <a href="#phuc-hoi-chuc-nang" class="block py-1.5 text-[13px] hover:text-annora-600 whitespace-normal">Phục hồi chức năng</a>
                                <a href="#khoa-cap-cuu" class="block py-1.5 text-[13px] hover:text-annora-600 whitespace-normal">Khoa Cấp cứu</a>
                            </div>
                            <div>
                                <p class="text-xs font-bold uppercase tracking-wider text-annora-700 pb-1.5 mb-1.5 border-b border-annora-100">Cận lâm sàng</p>
                                <a href="#chan-doan-hinh-anh" class="block py-1.5 text-[13px] hover:text-annora-600 whitespace-normal">Chẩn đoán hình ảnh: Siêu âm (2D, 4D, Doppler...) &amp; Chụp X-quang kỹ thuật số</a>
                                <a href="#xet-nghiem" class="block py-1.5 text-[13px] hover:text-annora-600 whitespace-normal">Xét nghiệm: Xét nghiệm máu, Sinh hóa &amp; Nước tiểu</a>
                            </div>
                        </div>
                    </li>

                    <!-- 4. Gói khám & Bảng giá -->
                    <li class="desktop-nav-item relative nav-dropdown-group">
                        <a href="#goi-kham" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 hover:bg-annora-600 transition rounded-sm">
                            <span>Gói khám &amp; Bảng giá</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-700 shadow-xl rounded-b-xl border border-slate-100 py-2 z-50">
                            <a href="#goi-tong-quat" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Gói khám sức khỏe tổng quát (Cá nhân / Doanh nghiệp)</a>
                            <a href="#goi-chuyen-sau" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Gói tầm soát chuyên sâu (Tim mạch, Tiểu đường, Nhi khoa, Cơ xương khớp...)</a>
                            <a href="#bang-gia-dich-vu" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Bảng giá dịch vụ niêm yết</a>
                        </div>
                    </li>

                    <!-- 5. Cẩm nang Y khoa -->
                    <li class="desktop-nav-item relative nav-dropdown-group">
                        <a href="#cam-nang-y-khoa" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 hover:bg-annora-600 transition rounded-sm">
                            <span>Cẩm nang Y khoa</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-700 shadow-xl rounded-b-xl border border-slate-100 py-2 z-50">
                            <a href="#bai-viet-benh-hoc" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Kiến thức bệnh học (Nội, Nhi, YHCT, PHCN)</a>
                            <a href="#bai-viet-chuan-bi" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Hướng dẫn chuẩn bị trước khi xét nghiệm / siêu âm / X-quang</a>
                            <a href="#bai-viet-tin-tuc" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Tin tức &amp; Hoạt động phòng khám</a>
                        </div>
                    </li>

                    <!-- 6. Hướng dẫn Khách hàng -->
                    <li class="desktop-nav-item relative nav-dropdown-group">
                        <a href="#huong-dan-khach-hang" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 hover:bg-annora-600 transition rounded-sm">
                            <span>Hướng dẫn Khách hàng</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown-menu absolute right-0 top-full w-72 bg-white text-slate-700 shadow-xl rounded-b-xl border border-slate-100 py-2 z-50">
                            <a href="#quy-trinh-kham" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Quy trình khám chữa bệnh</a>
                            <a href="#chinh-sach-bhyt" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Chính sách bảo hiểm y tế &amp; Bảo lãnh viện phí</a>
                            <a href="#cau-hoi-thuong-gap" class="block px-4 py-2 text-[13px] hover:bg-annora-50 hover:text-annora-700 whitespace-normal">Câu hỏi thường gặp (FAQ)</a>
                        </div>
                    </li>

                    <!-- 7. Liên hệ -->
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 hover:bg-annora-600 transition rounded-sm">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục nhanh nhỏ gọn hiển thị trên điện thoại (cuộn ngang mượt, không xuống dòng) -->
        <div class="lg:hidden w-full bg-annora-700 text-white border-t border-annora-800/40">
            <div class="flatsome-wrap flex items-center gap-1 overflow-x-auto py-1.5 text-[12px] font-medium" style="-webkit-overflow-scrolling: touch; scrollbar-width: none;">
                <a href="#trang-chu" class="whitespace-nowrap px-2.5 py-1 rounded-md hover:bg-annora-600">Trang chủ</a>
                <a href="#gioi-thieu" class="whitespace-nowrap px-2.5 py-1 rounded-md hover:bg-annora-600">Giới thiệu</a>
                <a href="#chuyen-khoa" class="whitespace-nowrap px-2.5 py-1 rounded-md hover:bg-annora-600">Chuyên khoa</a>
                <a href="#goi-kham" class="whitespace-nowrap px-2.5 py-1 rounded-md hover:bg-annora-600">Gói khám</a>
                <a href="#cam-nang-y-khoa" class="whitespace-nowrap px-2.5 py-1 rounded-md hover:bg-annora-600">Cẩm nang Y khoa</a>
                <a href="#huong-dan-khach-hang" class="whitespace-nowrap px-2.5 py-1 rounded-md hover:bg-annora-600">Hướng dẫn</a>
                <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 rounded-md hover:bg-annora-600">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- MENU DRAWER TRÊN ĐIỆN THOẠI (CHUẨN FLATSOME OFF-CANVAS)                -->
    <!-- ===================================================================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden transition-opacity"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[84%] max-w-[320px] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col overflow-hidden">
        <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-annora-50">
            <div class="flex items-center gap-2">
                <img
                    src="https://drive.google.com/thumbnail?id=1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O&sz=w300"
                    alt="Annora Clinic"
                    data-drive-id="1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O"
                    onerror="handleDriveError(this, 'ANNORA')"
                    class="h-8 w-auto object-contain"
                >
                <span class="text-sm font-bold text-annora-700">Annora Clinic</span>
            </div>
            <button id="mobile-menu-close" type="button" aria-label="Đóng danh mục" class="p-2 rounded-lg text-slate-600 hover:bg-white">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>

        <div class="flex-1 overflow-y-auto px-3 py-3 divide-y divide-slate-100 text-sm">
            <a href="#trang-chu" class="mobile-nav-link block py-2.5 px-2 font-semibold text-annora-700">1. Trang chủ</a>

            <!-- 2. Giới thiệu -->
            <div class="py-1.5">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between py-2 px-2 font-semibold text-slate-800">
                    <span>2. Giới thiệu</span>
                    <svg class="w-4 h-4 text-slate-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="mobile-acc-panel hidden pl-4 pb-2 space-y-1.5 text-[13px] text-slate-600">
                    <a href="#ve-annora" class="mobile-nav-link block py-1 hover:text-annora-600">Về Annora Clinic</a>
                    <a href="#doi-ngu-bac-si" class="mobile-nav-link block py-1 hover:text-annora-600">Đội ngũ Bác sĩ &amp; Chuyên gia</a>
                    <a href="#co-so-vat-chat" class="mobile-nav-link block py-1 hover:text-annora-600">Cơ sở vật chất &amp; Trang thiết bị</a>
                    <a href="#chung-nhan-bao-hiem" class="mobile-nav-link block py-1 hover:text-annora-600">Chứng nhận &amp; Đối tác bảo hiểm</a>
                </div>
            </div>

            <!-- 3. Chuyên khoa -->
            <div class="py-1.5">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between py-2 px-2 font-semibold text-slate-800">
                    <span>3. Chuyên khoa</span>
                    <svg class="w-4 h-4 text-slate-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="mobile-acc-panel hidden pl-4 pb-2 space-y-1.5 text-[13px] text-slate-600">
                    <p class="text-[11px] font-bold uppercase text-annora-700 pt-1">Khám &amp; Điều trị lâm sàng</p>
                    <a href="#khoa-noi" class="mobile-nav-link block py-1 hover:text-annora-600">Khoa Nội tổng quát</a>
                    <a href="#khoa-nhi" class="mobile-nav-link block py-1 hover:text-annora-600">Khoa Nhi</a>
                    <a href="#y-hoc-co-truyen" class="mobile-nav-link block py-1 hover:text-annora-600">Y học cổ truyền</a>
                    <a href="#phuc-hoi-chuc-nang" class="mobile-nav-link block py-1 hover:text-annora-600">Phục hồi chức năng</a>
                    <a href="#khoa-cap-cuu" class="mobile-nav-link block py-1 hover:text-annora-600">Khoa Cấp cứu</a>
                    <p class="text-[11px] font-bold uppercase text-annora-700 pt-2">Cận lâm sàng</p>
                    <a href="#chan-doan-hinh-anh" class="mobile-nav-link block py-1 hover:text-annora-600">Chẩn đoán hình ảnh (Siêu âm &amp; X-quang)</a>
                    <a href="#xet-nghiem" class="mobile-nav-link block py-1 hover:text-annora-600">Xét nghiệm (Máu, Sinh hóa &amp; Nước tiểu)</a>
                </div>
            </div>

            <!-- 4. Gói khám & Bảng giá -->
            <div class="py-1.5">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between py-2 px-2 font-semibold text-slate-800">
                    <span>4. Gói khám &amp; Bảng giá</span>
                    <svg class="w-4 h-4 text-slate-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="mobile-acc-panel hidden pl-4 pb-2 space-y-1.5 text-[13px] text-slate-600">
                    <a href="#goi-tong-quat" class="mobile-nav-link block py-1 hover:text-annora-600">Gói khám sức khỏe tổng quát</a>
                    <a href="#goi-chuyen-sau" class="mobile-nav-link block py-1 hover:text-annora-600">Gói tầm soát chuyên sâu</a>
                    <a href="#bang-gia-dich-vu" class="mobile-nav-link block py-1 hover:text-annora-600">Bảng giá dịch vụ niêm yết</a>
                </div>
            </div>

            <!-- 5. Cẩm nang Y khoa -->
            <div class="py-1.5">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between py-2 px-2 font-semibold text-slate-800">
                    <span>5. Cẩm nang Y khoa</span>
                    <svg class="w-4 h-4 text-slate-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="mobile-acc-panel hidden pl-4 pb-2 space-y-1.5 text-[13px] text-slate-600">
                    <a href="#bai-viet-benh-hoc" class="mobile-nav-link block py-1 hover:text-annora-600">Kiến thức bệnh học</a>
                    <a href="#bai-viet-chuan-bi" class="mobile-nav-link block py-1 hover:text-annora-600">Hướng dẫn chuẩn bị trước khi khám</a>
                    <a href="#bai-viet-tin-tuc" class="mobile-nav-link block py-1 hover:text-annora-600">Tin tức &amp; Hoạt động phòng khám</a>
                </div>
            </div>

            <!-- 6. Hướng dẫn Khách hàng -->
            <div class="py-1.5">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between py-2 px-2 font-semibold text-slate-800">
                    <span>6. Hướng dẫn Khách hàng</span>
                    <svg class="w-4 h-4 text-slate-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="mobile-acc-panel hidden pl-4 pb-2 space-y-1.5 text-[13px] text-slate-600">
                    <a href="#quy-trinh-kham" class="mobile-nav-link block py-1 hover:text-annora-600">Quy trình khám chữa bệnh</a>
                    <a href="#chinh-sach-bhyt" class="mobile-nav-link block py-1 hover:text-annora-600">Chính sách BHYT &amp; Bảo lãnh viện phí</a>
                    <a href="#cau-hoi-thuong-gap" class="mobile-nav-link block py-1 hover:text-annora-600">Câu hỏi thường gặp (FAQ)</a>
                </div>
            </div>

            <a href="#lien-he" class="mobile-nav-link block py-2.5 px-2 font-semibold text-slate-800">7. Liên hệ</a>
        </div>

        <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
            <p class="font-semibold text-annora-700">337 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng</p>
            <p>Hotline: <a href="tel:0707180294" class="font-bold text-annora-600">0707.180.294</a></p>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- MAIN CONTENT                                                          -->
    <!-- ===================================================================== -->
    <main id="trang-chu" class="w-full overflow-hidden">

        <!-- ================================================================= -->
        <!-- UX BUILDER SECTION 1: SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY             -->
        <!-- Hiển thị full 100% chiều ngang & trọn ảnh trên máy tính           -->
        <!-- ================================================================= -->
        <section aria-label="Banner giới thiệu" class="w-full bg-white py-1.5 sm:py-2 lg:py-0">
            <div class="w-[96%] mx-auto lg:w-full lg:max-w-full">
                <div id="hero-slider" class="relative w-full overflow-hidden rounded-xl lg:rounded-none shadow-sm lg:shadow-none bg-white">
                    <!-- Ảnh ẩn giữ đúng tỷ lệ gốc giúp banner hiển thị full toàn bộ, không bị cắt trên dưới -->
                    <img
                        src="https://drive.google.com/thumbnail?id=1-SAGOkHA_SuFtDz7q8hVJBap3uRQ0Uh7&sz=w2000"
                        alt=""
                        aria-hidden="true"
                        data-drive-id="1-SAGOkHA_SuFtDz7q8hVJBap3uRQ0Uh7"
                        onerror="handleDriveError(this, 'ANNORA CLINIC BANNER')"
                        class="w-full h-auto block opacity-0 pointer-events-none select-none min-h-[160px] sm:min-h-[260px]"
                    >

                    <!-- Banner 1 -->
                    <div class="banner-slide absolute inset-0 opacity-100 z-10 bg-white" data-slide="0">
                        <img
                            src="https://drive.google.com/thumbnail?id=1-SAGOkHA_SuFtDz7q8hVJBap3uRQ0Uh7&sz=w2000"
                            alt="Phòng Khám Đa Khoa Annora Clinic Đà Nẵng - Banner 1"
                            data-drive-id="1-SAGOkHA_SuFtDz7q8hVJBap3uRQ0Uh7"
                            onerror="handleDriveError(this, 'ANNORA CLINIC BANNER 1')"
                            class="w-full h-full object-contain object-center"
                        >
                    </div>

                    <!-- Banner 2 -->
                    <div class="banner-slide absolute inset-0 opacity-0 z-0 bg-white" data-slide="1">
                        <img
                            src="https://drive.google.com/thumbnail?id=1el-g026V99I_-L8gp0j-jKdiv_9aJ1kL&sz=w2000"
                            alt="Phòng Khám Đa Khoa Annora Clinic Đà Nẵng - Banner 2"
                            data-drive-id="1el-g026V99I_-L8gp0j-jKdiv_9aJ1kL"
                            onerror="handleDriveError(this, 'ANNORA CLINIC BANNER 2')"
                            class="w-full h-full object-contain object-center"
                        >
                    </div>

                    <!-- Nút chuyển trái / phải -->
                    <button id="banner-prev" type="button" aria-label="Banner trước" class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-white/85 hover:bg-white text-annora-700 flex items-center justify-center shadow-md transition">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
                    </button>
                    <button id="banner-next" type="button" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-white/85 hover:bg-white text-annora-700 flex items-center justify-center shadow-md transition">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                    </button>

                    <!-- Chấm tròn điều hướng -->
                    <div class="absolute bottom-2 sm:bottom-3 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2 bg-slate-900/35 backdrop-blur-sm px-2.5 py-1 rounded-full">
                        <button type="button" class="banner-dot w-2.5 h-2.5 rounded-full bg-white transition-all" data-index="0" aria-label="Chuyển banner 1"></button>
                        <button type="button" class="banner-dot w-2.5 h-2.5 rounded-full bg-white/50 transition-all" data-index="1" aria-label="Chuyển banner 2"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- UX BUILDER SECTION 2: GIỚI THIỆU ANNORA CLINIC                    -->
        <!-- ================================================================= -->
        <section id="gioi-thieu" class="py-10 sm:py-12 bg-white">
            <div class="flatsome-wrap">
                <div class="text-center mb-8">
                    <h2 class="flatsome-section-title text-xl sm:text-2xl lg:text-3xl font-bold text-annora-800 uppercase tracking-tight">Giới thiệu Annora Clinic</h2>
                    <p class="mt-3 text-sm text-slate-600 max-w-2xl mx-auto">Đồng hành chăm sóc sức khỏe toàn diện cho gia đình và doanh nghiệp tại Đà Nẵng với đội ngũ chuyên môn tận tâm và trang thiết bị hiện đại.</p>
                </div>

                <!-- Về Annora Clinic: Tầm nhìn, Sứ mệnh, Giá trị cốt lõi -->
                <div id="ve-annora" class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center mb-10 bg-annora-50/70 border border-annora-100 rounded-2xl p-4 sm:p-6">
                    <div class="lg:col-span-5">
                        <div class="overflow-hidden rounded-xl shadow-sm bg-white aspect-[4/3]">
                            <img
                                src="https://drive.google.com/thumbnail?id=1D1UnvPpXKuh7QNCmB-wN2k6vqzUnpf8S&sz=w1000"
                                alt="Về Phòng Khám Đa Khoa Annora Clinic"
                                data-drive-id="1D1UnvPpXKuh7QNCmB-wN2k6vqzUnpf8S"
                                onerror="handleDriveError(this, 'VE ANNORA CLINIC')"
                                class="w-full h-full object-cover"
                            >
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-4">
                        <h3 class="text-lg sm:text-xl font-bold text-annora-700">Về Phòng Khám Đa Khoa Annora Clinic</h3>
                        <p class="text-sm text-slate-600 leading-relaxed">Tọa lạc tại <strong>337 Minh Mạng, Phường Ngũ Hành Sơn, Tp.Đà Nẵng</strong>, Annora Clinic được xây dựng theo mô hình phòng khám đa khoa thân thiện, chuẩn mực, đặt sự an toàn và trải nghiệm của người bệnh làm trung tâm.</p>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-1">
                            <div class="bg-white rounded-xl p-3.5 border border-slate-100 shadow-sm">
                                <h4 class="text-sm font-bold text-annora-700 mb-1">Tầm nhìn</h4>
                                <p class="text-xs text-slate-600 leading-relaxed">Trở thành địa chỉ chăm sóc sức khỏe ban đầu đáng tin cậy hàng đầu tại Đà Nẵng và khu vực miền Trung.</p>
                            </div>
                            <div class="bg-white rounded-xl p-3.5 border border-slate-100 shadow-sm">
                                <h4 class="text-sm font-bold text-annora-700 mb-1">Sứ mệnh</h4>
                                <p class="text-xs text-slate-600 leading-relaxed">Mang đến dịch vụ y tế chất lượng cao, chẩn đoán chính xác, chi phí minh bạch và chăm sóc tận tình.</p>
                            </div>
                            <div class="bg-white rounded-xl p-3.5 border border-slate-100 shadow-sm">
                                <h4 class="text-sm font-bold text-annora-700 mb-1">Giá trị cốt lõi</h4>
                                <p class="text-xs text-slate-600 leading-relaxed">Tận tâm – Chuẩn xác – An toàn – Minh bạch trong từng quy trình thăm khám và điều trị.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 3 Thẻ giới thiệu: Đội ngũ bác sĩ, Cơ sở vật chất, Chứng nhận & Bảo hiểm -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                    <!-- Đội ngũ Bác sĩ & Chuyên gia -->
                    <article id="doi-ngu-bac-si" class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
                            <img
                                src="https://drive.google.com/thumbnail?id=1NSpjbWRz3DFWogOFqtvYjmfBYo565iaS&sz=w900"
                                alt="Đội ngũ Bác sĩ và Chuyên gia Annora Clinic"
                                data-drive-id="1NSpjbWRz3DFWogOFqtvYjmfBYo565iaS"
                                onerror="handleDriveError(this, 'DOI NGU BAC SI')"
                                class="w-full h-full object-cover"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-annora-800 mb-1.5">Đội ngũ Bác sĩ &amp; Chuyên gia</h3>
                            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed flex-1">Quy tụ các bác sĩ giàu kinh nghiệm thuộc chuyên khoa Nội, Nhi, Y học cổ truyền, Phục hồi chức năng và Cận lâm sàng, luôn lắng nghe và tư vấn kỹ lưỡng.</p>
                        </div>
                    </article>

                    <!-- Cơ sở vật chất & Trang thiết bị -->
                    <article id="co-so-vat-chat" class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                        <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
                            <img
                                src="https://drive.google.com/thumbnail?id=1V8iIMGCf3cu0qDEKMt5BKEs4VTOFcDTG&sz=w900"
                                alt="Cơ sở vật chất và Trang thiết bị Annora Clinic"
                                data-drive-id="1V8iIMGCf3cu0qDEKMt5BKEs4VTOFcDTG"
                                onerror="handleDriveError(this, 'CO SO VAT CHAT')"
                                class="w-full h-full object-cover"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-annora-800 mb-1.5">Cơ sở vật chất &amp; Trang thiết bị</h3>
                            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed flex-1">Không gian khám chữa bệnh khang trang, vô khuẩn cùng hệ thống máy siêu âm màu 2D/4D/Doppler, X-quang kỹ thuật số và phòng xét nghiệm hiện đại.</p>
                        </div>
                    </article>

                    <!-- Chứng nhận & Đối tác bảo hiểm -->
                    <article id="chung-nhan-bao-hiem" class="bg-annora-50 border border-annora-200 rounded-xl p-5 shadow-sm flex flex-col justify-between">
                        <div>
                            <div class="w-11 h-11 rounded-xl bg-annora-600 text-white flex items-center justify-center mb-3">
                                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                                </svg>
                            </div>
                            <h3 class="text-base font-bold text-annora-800 mb-2">Chứng nhận &amp; Đối tác bảo hiểm</h3>
                            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-3">Annora Clinic được Sở Y tế cấp phép hoạt động đầy đủ chuyên khoa, tuân thủ nghiêm ngặt quy trình kiểm soát nhiễm khuẩn và an toàn người bệnh.</p>
                            <ul class="space-y-1.5 text-xs sm:text-sm text-slate-700">
                                <li class="flex items-start gap-2"><span class="text-annora-600 font-bold">•</span><span>Hỗ trợ hồ sơ thanh toán Bảo hiểm y tế &amp; Bảo hiểm sức khỏe.</span></li>
                                <li class="flex items-start gap-2"><span class="text-annora-600 font-bold">•</span><span>Liên kết bảo lãnh viện phí nhanh chóng với nhiều hãng bảo hiểm uy tín.</span></li>
                                <li class="flex items-start gap-2"><span class="text-annora-600 font-bold">•</span><span>Xuất đầy đủ hóa đơn điện tử, hồ sơ bệnh án minh bạch.</span></li>
                            </ul>
                        </div>
                        <a href="#chinh-sach-bhyt" class="mt-4 inline-flex items-center gap-1 text-xs sm:text-sm font-semibold text-annora-700 hover:text-annora-500">
                            <span>Xem chính sách bảo hiểm</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                        </a>
                    </article>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- UX BUILDER SECTION 3: CHUYÊN KHOA (2 CỘT TRÊN ĐIỆN THOẠI)         -->
        <!-- Không dùng nhãn dán, tên hiển thị đầy đủ không tràn/cắt chữ       -->
        <!-- ================================================================= -->
        <section id="chuyen-khoa" class="py-10 sm:py-12 bg-slate-50 border-y border-slate-100">
            <div class="flatsome-wrap">
                <div class="text-center mb-8">
                    <h2 class="flatsome-section-title text-xl sm:text-2xl lg:text-3xl font-bold text-annora-800 uppercase tracking-tight">Chuyên khoa khám &amp; điều trị</h2>
                    <p class="mt-3 text-sm text-slate-600 max-w-2xl mx-auto">Hệ thống chuyên khoa lâm sàng và cận lâm sàng đồng bộ giúp chẩn đoán chính xác và điều trị hiệu quả.</p>
                </div>

                <!-- Nhóm 1: Khám & Điều trị lâm sàng -->
                <div class="mb-9">
                    <div class="flex items-center justify-between border-b border-slate-200 pb-2 mb-5">
                        <h3 class="text-base sm:text-lg font-bold text-annora-700">Khám &amp; Điều trị lâm sàng</h3>
                    </div>

                    <!-- Chia 2 cột trên điện thoại, 3 cột trên tablet, 5 cột trên máy tính -->
                    <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4">
                        <!-- 1. Khoa Nội tổng quát -->
                        <div id="khoa-noi" class="searchable-item bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-title="Khoa Nội tổng quát">
                            <div class="aspect-[4/3] bg-slate-100 overflow-hidden">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1e5ffBndxYJ5D1qgjtjpfnwz-4fx6piA_&sz=w800"
                                    alt="Khoa Nội tổng quát"
                                    data-drive-id="1e5ffBndxYJ5D1qgjtjpfnwz-4fx6piA_"
                                    onerror="handleDriveError(this, 'KHOA NOI')"
                                    class="w-full h-full object-cover hover:scale-105 transition duration-300"
                                >
                            </div>
                            <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                                <div>
                                    <h4 class="card-title-safe text-[13px] sm:text-sm font-bold text-slate-800 leading-snug mb-1.5">Khoa Nội tổng quát</h4>
                                    <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed">Khám, chẩn đoán và quản lý bệnh lý tim mạch, hô hấp, tiêu hóa, nội tiết, huyết áp, tiểu đường.</p>
                                </div>
                                <button type="button" onclick="openServiceModal('Khoa Nội tổng quát', 'Khám và điều trị toàn diện các bệnh lý nội khoa: Tăng huyết áp, rối loạn mỡ máu, đái tháo đường, viêm dạ dày - đại tràng, bệnh lý đường hô hấp và tư vấn theo dõi sức khỏe định kỳ cho người trưởng thành và người cao tuổi.')" class="mt-3 w-full py-1.5 px-2 rounded-lg bg-annora-50 hover:bg-annora-600 text-annora-700 hover:text-white text-[12px] font-semibold transition">Xem chi tiết</button>
                            </div>
                        </div>

                        <!-- 2. Khoa Nhi -->
                        <div id="khoa-nhi" class="searchable-item bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-title="Khoa Nhi">
                            <div class="aspect-[4/3] bg-slate-100 overflow-hidden">
                                <img
                                    src="https://drive.google.com/thumbnail?id=18HNNg4JqWZ0UgUd9LnqoZF61Nbbsv4xA&sz=w800"
                                    alt="Khoa Nhi"
                                    data-drive-id="18HNNg4JqWZ0UgUd9LnqoZF61Nbbsv4xA"
                                    onerror="handleDriveError(this, 'KHOA NHI')"
                                    class="w-full h-full object-cover hover:scale-105 transition duration-300"
                                >
                            </div>
                            <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                                <div>
                                    <h4 class="card-title-safe text-[13px] sm:text-sm font-bold text-slate-800 leading-snug mb-1.5">Khoa Nhi</h4>
                                    <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed">Chăm sóc sức khỏe trẻ em từ sơ sinh đến thiếu niên: khám hô hấp, tiêu hóa, dinh dưỡng và phát triển.</p>
                                </div>
                                <button type="button" onclick="openServiceModal('Khoa Nhi', 'Thăm khám nhẹ nhàng, hạn chế lạm dụng kháng sinh. Điều trị hiệu quả các bệnh lý thường gặp ở trẻ nhỏ như viêm đường hô hấp, sốt siêu vi, rối loạn tiêu hóa, biếng ăn, suy dinh dưỡng và tư vấn phát triển thể chất.')" class="mt-3 w-full py-1.5 px-2 rounded-lg bg-annora-50 hover:bg-annora-600 text-annora-700 hover:text-white text-[12px] font-semibold transition">Xem chi tiết</button>
                            </div>
                        </div>

                        <!-- 3. Y học cổ truyền -->
                        <div id="y-hoc-co-truyen" class="searchable-item bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-title="Y học cổ truyền">
                            <div class="aspect-[4/3] bg-slate-100 overflow-hidden">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1wczZwRKvUn5lmDEKvLB2NWPBgcqEb785&sz=w800"
                                    alt="Y học cổ truyền"
                                    data-drive-id="1wczZwRKvUn5lmDEKvLB2NWPBgcqEb785"
                                    onerror="handleDriveError(this, 'Y HOC CO TRUYEN')"
                                    class="w-full h-full object-cover hover:scale-105 transition duration-300"
                                >
                            </div>
                            <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                                <div>
                                    <h4 class="card-title-safe text-[13px] sm:text-sm font-bold text-slate-800 leading-snug mb-1.5">Y học cổ truyền</h4>
                                    <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed">Châm cứu, cấy chỉ, xoa bóp bấm huyệt, giác hơi, điều trị đau vai gáy, thoái hóa khớp và mất ngủ.</p>
                                </div>
                                <button type="button" onclick="openServiceModal('Y học cổ truyền', 'Kết hợp tinh hoa Đông y và chẩn đoán y học hiện đại: Châm cứu, điện châm, thủy châm, xoa bóp bấm huyệt, kê đơn thảo dược hỗ trợ điều trị đau thần kinh tọa, đau cổ vai gáy, mất ngủ kéo dài và suy nhược cơ thể.')" class="mt-3 w-full py-1.5 px-2 rounded-lg bg-annora-50 hover:bg-annora-600 text-annora-700 hover:text-white text-[12px] font-semibold transition">Xem chi tiết</button>
                            </div>
                        </div>

                        <!-- 4. Phục hồi chức năng -->
                        <div id="phuc-hoi-chuc-nang" class="searchable-item bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-title="Phục hồi chức năng">
                            <div class="aspect-[4/3] bg-slate-100 overflow-hidden">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1-oLFf-giDtZuiV-dLChF3tUnesE-hsh1&sz=w800"
                                    alt="Phục hồi chức năng"
                                    data-drive-id="1-oLFf-giDtZuiV-dLChF3tUnesE-hsh1"
                                    onerror="handleDriveError(this, 'PHUC HOI CHUC NANG')"
                                    class="w-full h-full object-cover hover:scale-105 transition duration-300"
                                >
                            </div>
                            <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                                <div>
                                    <h4 class="card-title-safe text-[13px] sm:text-sm font-bold text-slate-800 leading-snug mb-1.5">Phục hồi chức năng</h4>
                                    <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed">Vật lý trị liệu, kéo giãn cột sống, siêu âm trị liệu, phục hồi vận động sau chấn thương và tai biến.</p>
                                </div>
                                <button type="button" onclick="openServiceModal('Phục hồi chức năng', 'Xây dựng phác đồ tập luyện và vật lý trị liệu cá nhân hóa cho bệnh nhân thoát vị đĩa đệm, đau lưng mạn tính, chấn thương thể thao, sau phẫu thuật cơ xương khớp và phục hồi vận động sau đột quỵ.')" class="mt-3 w-full py-1.5 px-2 rounded-lg bg-annora-50 hover:bg-annora-600 text-annora-700 hover:text-white text-[12px] font-semibold transition">Xem chi tiết</button>
                            </div>
                        </div>

                        <!-- 5. Khoa Cấp cứu -->
                        <div id="khoa-cap-cuu" class="searchable-item col-span-2 sm:col-span-1 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-title="Khoa Cấp cứu">
                            <div class="aspect-[4/3] bg-slate-100 overflow-hidden">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1mB4Gde7pJdKrYtgyK2WqUHM22CLWDt4X&sz=w800"
                                    alt="Khoa Cấp cứu"
                                    data-drive-id="1mB4Gde7pJdKrYtgyK2WqUHM22CLWDt4X"
                                    onerror="handleDriveError(this, 'KHOA CAP CUU')"
                                    class="w-full h-full object-cover hover:scale-105 transition duration-300"
                                >
                            </div>
                            <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                                <div>
                                    <h4 class="card-title-safe text-[13px] sm:text-sm font-bold text-slate-800 leading-snug mb-1.5">Khoa Cấp cứu</h4>
                                    <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed">Tiếp nhận sơ cấp cứu ban đầu, xử trí vết thương, truyền dịch, ổn định dấu hiệu sinh tồn kịp thời.</p>
                                </div>
                                <button type="button" onclick="openServiceModal('Khoa Cấp cứu', 'Sẵn sàng tiếp nhận xử trí nhanh các tình huống cấp cứu nội - ngoại khoa, khâu thẩm mỹ vết thương phần mềm, theo dõi sinh hiệu liên tục và hỗ trợ chuyển viện an toàn khi cần thiết.')" class="mt-3 w-full py-1.5 px-2 rounded-lg bg-annora-50 hover:bg-annora-600 text-annora-700 hover:text-white text-[12px] font-semibold transition">Xem chi tiết</button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nhóm 2: Cận lâm sàng (Chẩn đoán hình ảnh & Xét nghiệm) -->
                <div>
                    <div class="flex items-center justify-between border-b border-slate-200 pb-2 mb-5">
                        <h3 class="text-base sm:text-lg font-bold text-annora-700">Cận lâm sàng (Chẩn đoán hình ảnh &amp; Xét nghiệm)</h3>
                    </div>

                    <!-- Chia 2 cột trên điện thoại và máy tính -->
                    <div class="grid grid-cols-2 gap-3 sm:gap-5">
                        <!-- Chẩn đoán hình ảnh -->
                        <div id="chan-doan-hinh-anh" class="searchable-item bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col lg:flex-row" data-title="Chẩn đoán hình ảnh Siêu âm 2D 4D Doppler X-quang kỹ thuật số">
                            <div class="lg:w-5/12 aspect-[4/3] lg:aspect-auto bg-slate-100 overflow-hidden flex-shrink-0">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1xJI9jJ-DTt3HHs4DInuHKe6dI_do3Rz_&sz=w900"
                                    alt="Chẩn đoán hình ảnh Siêu âm và X-quang kỹ thuật số"
                                    data-drive-id="1xJI9jJ-DTt3HHs4DInuHKe6dI_do3Rz_"
                                    onerror="handleDriveError(this, 'CHAN DOAN HINH ANH')"
                                    class="w-full h-full object-cover"
                                >
                            </div>
                            <div class="p-2.5 sm:p-4 lg:p-5 flex-1 flex flex-col justify-between">
                                <div>
                                    <h4 class="card-title-safe text-[13px] sm:text-base font-bold text-annora-800 leading-snug mb-1.5">Chẩn đoán hình ảnh: Siêu âm (2D, 4D, Doppler...) &amp; Chụp X-quang kỹ thuật số</h4>
                                    <p class="text-[11.5px] sm:text-sm text-slate-600 leading-relaxed">Hệ thống siêu âm màu sắc nét (ổ bụng, tuyến giáp, tuyến vú, tim mạch, thai 4D) và chụp X-quang kỹ thuật số liều tia thấp trả kết quả nhanh chóng.</p>
                                </div>
                                <button type="button" onclick="openServiceModal('Chẩn đoán hình ảnh', 'Bao gồm: Siêu âm tổng quát 2D, siêu âm thai 4D, siêu âm Doppler tim mạch và mạch máu, siêu âm tuyến giáp - tuyến vú - cơ xương khớp; Chụp X-quang kỹ thuật số tim phổi, cột sống, xương khớp rõ nét với quy trình an toàn bức xạ.')" class="mt-3 self-start py-1.5 px-3 rounded-lg bg-annora-50 hover:bg-annora-600 text-annora-700 hover:text-white text-[12px] font-semibold transition">Xem chi tiết</button>
                            </div>
                        </div>

                        <!-- Xét nghiệm -->
                        <div id="xet-nghiem" class="searchable-item bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col lg:flex-row" data-title="Xét nghiệm máu Sinh hóa Nước tiểu">
                            <div class="lg:w-5/12 aspect-[4/3] lg:aspect-auto bg-slate-100 overflow-hidden flex-shrink-0">
                                <img
                                    src="https://drive.google.com/thumbnail?id=1nhp-JxyCjjoid8TP2XqTo7Fj93942atD&sz=w900"
                                    alt="Xét nghiệm máu, Sinh hóa và Nước tiểu"
                                    data-drive-id="1nhp-JxyCjjoid8TP2XqTo7Fj93942atD"
                                    onerror="handleDriveError(this, 'XET NGHIEM')"
                                    class="w-full h-full object-cover"
                                >
                            </div>
                            <div class="p-2.5 sm:p-4 lg:p-5 flex-1 flex flex-col justify-between">
                                <div>
                                    <h4 class="card-title-safe text-[13px] sm:text-base font-bold text-annora-800 leading-snug mb-1.5">Xét nghiệm: Xét nghiệm máu, Sinh hóa &amp; Nước tiểu</h4>
                                    <p class="text-[11.5px] sm:text-sm text-slate-600 leading-relaxed">Thực hiện đầy đủ xét nghiệm huyết học, sinh hóa gan thận, mỡ máu, đường huyết, miễn dịch, tầm soát dấu ấn ung thư và tổng phân tích nước tiểu.</p>
                                </div>
                                <button type="button" onclick="openServiceModal('Khoa Xét nghiệm', 'Hệ thống phân tích tự động đạt chuẩn nội kiểm - ngoại kiểm nghiêm ngặt: Tổng phân tích tế bào máu, đánh giá chức năng gan - thận, HbA1c, bộ mỡ máu, axit uric, tuyến giáp, viêm gan B/C và xét nghiệm nước tiểu.')" class="mt-3 self-start py-1.5 px-3 rounded-lg bg-annora-50 hover:bg-annora-600 text-annora-700 hover:text-white text-[12px] font-semibold transition">Xem chi tiết</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- UX BUILDER SECTION 4: GÓI KHÁM & BẢNG GIÁ (2 CỘT TRÊN MOBILE)     -->
        <!-- ================================================================= -->
        <section id="goi-kham" class="py-10 sm:py-12 bg-white">
            <div class="flatsome-wrap">
                <div class="text-center mb-8">
                    <h2 class="flatsome-section-title text-xl sm:text-2xl lg:text-3xl font-bold text-annora-800 uppercase tracking-tight">Gói khám &amp; Bảng giá</h2>
                    <p class="mt-3 text-sm text-slate-600 max-w-2xl mx-auto">Các gói khám được thiết kế khoa học, phù hợp nhiều độ tuổi và nhu cầu tầm soát với chi phí niêm yết công khai.</p>
                </div>

                <!-- Danh sách 4 gói khám chính: 2 cột trên điện thoại, 4 cột trên máy tính -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5 mb-10">
                    <!-- Gói 1 -->
                    <div id="goi-tong-quat" class="searchable-item bg-white border border-slate-200 rounded-xl p-3 sm:p-5 shadow-sm hover:border-annora-500 transition flex flex-col justify-between" data-title="Gói khám sức khỏe tổng quát Cá nhân">
                        <div>
                            <h3 class="card-title-safe text-[13px] sm:text-base font-bold text-annora-800 leading-snug mb-2">Gói khám sức khỏe tổng quát (Cá nhân)</h3>
                            <p class="text-sm sm:text-lg font-bold text-annora-600 mb-3">Từ 1.200.000đ</p>
                            <ul class="space-y-1.5 text-[11.5px] sm:text-xs text-slate-600">
                                <li>• Khám Nội tổng quát, đo huyết áp, BMI</li>
                                <li>• Xét nghiệm máu, gan, thận, mỡ máu, đường huyết</li>
                                <li>• Tổng phân tích nước tiểu</li>
                                <li>• Siêu âm ổ bụng &amp; Chụp X-quang tim phổi</li>
                            </ul>
                        </div>
                        <button type="button" onclick="selectPackageForQuote('Gói khám sức khỏe tổng quát (Cá nhân)')" class="mt-4 w-full py-2 px-2.5 rounded-lg bg-annora-600 hover:bg-annora-700 text-white text-xs font-semibold transition">Nhận báo giá</button>
                    </div>

                    <!-- Gói 2 -->
                    <div class="searchable-item bg-white border border-slate-200 rounded-xl p-3 sm:p-5 shadow-sm hover:border-annora-500 transition flex flex-col justify-between" data-title="Gói khám sức khỏe tổng quát Doanh nghiệp">
                        <div>
                            <h3 class="card-title-safe text-[13px] sm:text-base font-bold text-annora-800 leading-snug mb-2">Gói khám sức khỏe tổng quát (Doanh nghiệp)</h3>
                            <p class="text-sm sm:text-lg font-bold text-annora-600 mb-3">Thiết kế theo yêu cầu</p>
                            <ul class="space-y-1.5 text-[11.5px] sm:text-xs text-slate-600">
                                <li>• Đáp ứng quy định khám định kỳ Thông tư Bộ Y tế</li>
                                <li>• Linh hoạt danh mục theo ngân sách công ty</li>
                                <li>• Hỗ trợ lấy mẫu tận nơi, trả hồ sơ nhanh</li>
                                <li>• Chiết khấu ưu đãi theo số lượng nhân sự</li>
                            </ul>
                        </div>
                        <button type="button" onclick="selectPackageForQuote('Gói khám sức khỏe tổng quát (Doanh nghiệp)')" class="mt-4 w-full py-2 px-2.5 rounded-lg bg-annora-600 hover:bg-annora-700 text-white text-xs font-semibold transition">Nhận báo giá</button>
                    </div>

                    <!-- Gói 3 -->
                    <div id="goi-chuyen-sau" class="searchable-item bg-white border border-slate-200 rounded-xl p-3 sm:p-5 shadow-sm hover:border-annora-500 transition flex flex-col justify-between" data-title="Gói tầm soát Tim mạch và Tiểu đường">
                        <div>
                            <h3 class="card-title-safe text-[13px] sm:text-base font-bold text-annora-800 leading-snug mb-2">Gói tầm soát Tim mạch &amp; Tiểu đường</h3>
                            <p class="text-sm sm:text-lg font-bold text-annora-600 mb-3">Từ 1.650.000đ</p>
                            <ul class="space-y-1.5 text-[11.5px] sm:text-xs text-slate-600">
                                <li>• Khám chuyên sâu Nội Tim mạch – Nội tiết</li>
                                <li>• Điện tâm đồ (ECG), siêu âm Doppler tim</li>
                                <li>• Xét nghiệm Glucose, HbA1c, bộ mỡ máu 4 chỉ số</li>
                                <li>• Tư vấn chế độ dinh dưỡng &amp; dự phòng biến chứng</li>
                            </ul>
                        </div>
                        <button type="button" onclick="selectPackageForQuote('Gói tầm soát Tim mạch & Tiểu đường')" class="mt-4 w-full py-2 px-2.5 rounded-lg bg-annora-600 hover:bg-annora-700 text-white text-xs font-semibold transition">Nhận báo giá</button>
                    </div>

                    <!-- Gói 4 -->
                    <div class="searchable-item bg-white border border-slate-200 rounded-xl p-3 sm:p-5 shadow-sm hover:border-annora-500 transition flex flex-col justify-between" data-title="Gói tầm soát Nhi khoa và Cơ xương khớp">
                        <div>
                            <h3 class="card-title-safe text-[13px] sm:text-base font-bold text-annora-800 leading-snug mb-2">Gói tầm soát Nhi khoa &amp; Cơ xương khớp</h3>
                            <p class="text-sm sm:text-lg font-bold text-annora-600 mb-3">Từ 1.150.000đ</p>
                            <ul class="space-y-1.5 text-[11.5px] sm:text-xs text-slate-600">
                                <li>• Tầm soát vi chất, dinh dưỡng &amp; phát triển cho trẻ</li>
                                <li>• Khám chuyên sâu Cơ xương khớp, cột sống</li>
                                <li>• Chụp X-quang, siêu âm khớp &amp; xét nghiệm canxi, gout</li>
                                <li>• Tư vấn vật lý trị liệu &amp; phục hồi chức năng</li>
                            </ul>
                        </div>
                        <button type="button" onclick="selectPackageForQuote('Gói tầm soát Nhi khoa & Cơ xương khớp')" class="mt-4 w-full py-2 px-2.5 rounded-lg bg-annora-600 hover:bg-annora-700 text-white text-xs font-semibold transition">Nhận báo giá</button>
                    </div>
                </div>

                <!-- Bảng giá dịch vụ niêm yết -->
                <div id="bang-gia-dich-vu" class="bg-slate-50 border border-slate-200 rounded-2xl p-4 sm:p-6">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
                        <h3 class="text-base sm:text-lg font-bold text-annora-800">Bảng giá dịch vụ niêm yết tham khảo</h3>
                        <a href="#form-bao-gia" class="text-xs sm:text-sm font-semibold text-annora-600 hover:underline">Yêu cầu gửi bảng giá đầy đủ →</a>
                    </div>
                    <div class="overflow-x-auto bg-white rounded-xl border border-slate-200">
                        <table class="w-full text-left border-collapse text-xs sm:text-sm">
                            <thead>
                                <tr class="bg-annora-700 text-white">
                                    <th class="py-2.5 px-3 sm:px-4 font-semibold">Danh mục dịch vụ</th>
                                    <th class="py-2.5 px-3 sm:px-4 font-semibold">Nội dung thực hiện</th>
                                    <th class="py-2.5 px-3 sm:px-4 font-semibold text-right whitespace-nowrap">Chi phí niêm yết</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-100 text-slate-700">
                                <tr class="hover:bg-annora-50/40">
                                    <td class="py-2.5 px-3 sm:px-4 font-medium">Khám chuyên khoa Lâm sàng</td>
                                    <td class="py-2.5 px-3 sm:px-4">Nội tổng quát, Khoa Nhi, Y học cổ truyền, PHCN</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-semibold text-annora-700 whitespace-nowrap">150.000đ – 200.000đ</td>
                                </tr>
                                <tr class="hover:bg-annora-50/40">
                                    <td class="py-2.5 px-3 sm:px-4 font-medium">Siêu âm 2D / Tuyến giáp / Ổ bụng</td>
                                    <td class="py-2.5 px-3 sm:px-4">Siêu âm màu kỹ thuật số có hình ảnh in màu</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-semibold text-annora-700 whitespace-nowrap">180.000đ – 250.000đ</td>
                                </tr>
                                <tr class="hover:bg-annora-50/40">
                                    <td class="py-2.5 px-3 sm:px-4 font-medium">Siêu âm 4D / Doppler mạch máu</td>
                                    <td class="py-2.5 px-3 sm:px-4">Siêu âm tim, Doppler mạch máu, thai 4D</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-semibold text-annora-700 whitespace-nowrap">350.000đ – 450.000đ</td>
                                </tr>
                                <tr class="hover:bg-annora-50/40">
                                    <td class="py-2.5 px-3 sm:px-4 font-medium">Chụp X-quang kỹ thuật số</td>
                                    <td class="py-2.5 px-3 sm:px-4">Tim phổi thẳng, cột sống, xương khớp (1 tư thế)</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-semibold text-annora-700 whitespace-nowrap">150.000đ – 220.000đ</td>
                                </tr>
                                <tr class="hover:bg-annora-50/40">
                                    <td class="py-2.5 px-3 sm:px-4 font-medium">Xét nghiệm cơ bản</td>
                                    <td class="py-2.5 px-3 sm:px-4">Công thức máu, sinh hóa gan/thận, đường huyết, nước tiểu</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-semibold text-annora-700 whitespace-nowrap">Từ 60.000đ / chỉ số</td>
                                </tr>
                                <tr class="hover:bg-annora-50/40">
                                    <td class="py-2.5 px-3 sm:px-4 font-medium">Vật lý trị liệu – Châm cứu</td>
                                    <td class="py-2.5 px-3 sm:px-4">Điện châm, xoa bóp bấm huyệt, kéo giãn cột sống</td>
                                    <td class="py-2.5 px-3 sm:px-4 text-right font-semibold text-annora-700 whitespace-nowrap">150.000đ – 300.000đ</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- UX BUILDER SECTION 5: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ             -->
        <!-- Cẩm nang Y khoa (Tin tức & Kiến thức)                             -->
        <!-- ================================================================= -->
        <section id="cam-nang-y-khoa" class="py-10 sm:py-12 bg-slate-50 border-y border-slate-100">
            <div class="flatsome-wrap">
                <div class="text-center mb-6">
                    <h2 class="flatsome-section-title text-xl sm:text-2xl lg:text-3xl font-bold text-annora-800 uppercase tracking-tight">Cẩm nang Y khoa</h2>
                    <p class="mt-3 text-sm text-slate-600 max-w-2xl mx-auto">Tổng hợp kiến thức bệnh học, hướng dẫn chuẩn bị trước khi thăm khám và các hoạt động mới nhất tại Annora Clinic.</p>
                </div>

                <!-- Bộ lọc danh mục bài viết gọn gàng -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-7">
                    <button type="button" data-cat="all" class="article-filter-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-annora-600 text-white transition">Tất cả bài viết</button>
                    <button type="button" data-cat="benh-hoc" class="article-filter-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-annora-500 transition">Kiến thức bệnh học</button>
                    <button type="button" data-cat="chuan-bi" class="article-filter-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-annora-500 transition">Hướng dẫn chuẩn bị</button>
                    <button type="button" data-cat="tin-tuc" class="article-filter-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-annora-500 transition">Tin tức phòng khám</button>
                </div>

                <!-- Lưới bài viết: 2 cột trên điện thoại, 3 cột trên máy tính -->
                <div class="grid grid-cols-2 lg:grid-cols-3 gap-3 sm:gap-5">
                    <!-- Bài 1: Kiến thức bệnh học -->
                    <article id="bai-viet-benh-hoc" data-category="benh-hoc" class="article-card searchable-item bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-title="Kiến thức bệnh học Nội Nhi Y học cổ truyền Phục hồi chức năng">
                        <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
                            <img
                                src="https://drive.google.com/thumbnail?id=1uibxqL1ZjXDQULuM4prJFAoEHKDJ2xnB&sz=w900"
                                alt="Kiến thức bệnh học Nội, Nhi, YHCT, PHCN"
                                data-drive-id="1uibxqL1ZjXDQULuM4prJFAoEHKDJ2xnB"
                                onerror="handleDriveError(this, 'KIEN THUC BENH HOC')"
                                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[11px] font-semibold text-annora-600 mb-1">Kiến thức bệnh học (Nội, Nhi, YHCT, PHCN)</p>
                                <h3 class="card-title-safe text-[13px] sm:text-base font-bold text-slate-800 leading-snug mb-2">Dấu hiệu sớm bệnh lý tim mạch, hô hấp ở trẻ nhỏ và đau cột sống cần khám ngay</h3>
                                <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed">Nhận biết các triệu chứng cảnh báo sớm về huyết áp, đường huyết, ho kéo dài ở trẻ em và đau thần kinh tọa để điều trị kịp thời.</p>
                            </div>
                            <button type="button" onclick="openServiceModal('Kiến thức bệnh học (Nội, Nhi, YHCT, PHCN)', 'Việc thăm khám định kỳ và nhận diện sớm dấu hiệu bất thường giúp rút ngắn thời gian điều trị và giảm nguy cơ biến chứng. Tại Annora Clinic, bác sĩ các chuyên khoa Nội, Nhi, Y học cổ truyền và Phục hồi chức năng luôn phối hợp hội chẩn để đưa ra lộ trình chăm sóc tối ưu nhất cho người bệnh.')" class="mt-3 text-left text-xs font-semibold text-annora-700 hover:text-annora-500">Đọc tiếp →</button>
                        </div>
                    </article>

                    <!-- Bài 2: Hướng dẫn chuẩn bị -->
                    <article id="bai-viet-chuan-bi" data-category="chuan-bi" class="article-card searchable-item bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-title="Hướng dẫn chuẩn bị trước khi xét nghiệm siêu âm X-quang">
                        <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
                            <img
                                src="https://drive.google.com/thumbnail?id=1CpM6qH7eipxlZjRkp9ZBGHwKcsPbskLg&sz=w900"
                                alt="Hướng dẫn chuẩn bị trước khi xét nghiệm, siêu âm, X-quang"
                                data-drive-id="1CpM6qH7eipxlZjRkp9ZBGHwKcsPbskLg"
                                onerror="handleDriveError(this, 'HUONG DAN CHUAN BI')"
                                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[11px] font-semibold text-annora-600 mb-1">Hướng dẫn chuẩn bị</p>
                                <h3 class="card-title-safe text-[13px] sm:text-base font-bold text-slate-800 leading-snug mb-2">Hướng dẫn chuẩn bị trước khi xét nghiệm máu, siêu âm và chụp X-quang</h3>
                                <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed">Cần nhịn ăn 8–10 giờ trước khi xét nghiệm đường huyết, mỡ máu; uống đủ nước khi siêu âm bụng dưới và mặc trang phục thoải mái khi chụp X-quang.</p>
                            </div>
                            <button type="button" onclick="openServiceModal('Hướng dẫn chuẩn bị trước khi xét nghiệm / siêu âm / X-quang', '1. Xét nghiệm máu: Nhịn ăn 8–10 tiếng trước khi lấy mẫu (có thể uống nước lọc), tránh rượu bia và cà phê 24 giờ trước đó.\n2. Siêu âm ổ bụng: Nên nhịn ăn khoảng 6 tiếng để khảo sát rõ túi mật; uống nước và nhịn tiểu khoảng 30–60 phút nếu siêu âm tiểu khung.\n3. Chụp X-quang: Mặc áo quần rộng, không mang trang sức kim loại vùng cần chụp; báo ngay cho kỹ thuật viên nếu đang mang thai hoặc nghi ngờ mang thai.')" class="mt-3 text-left text-xs font-semibold text-annora-700 hover:text-annora-500">Đọc tiếp →</button>
                        </div>
                    </article>

                    <!-- Bài 3: Tin tức & Hoạt động phòng khám -->
                    <article id="bai-viet-tin-tuc" data-category="tin-tuc" class="article-card searchable-item col-span-2 lg:col-span-1 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-title="Tin tức và Hoạt động phòng khám Annora Clinic">
                        <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
                            <img
                                src="https://drive.google.com/thumbnail?id=1i1I-4Q6xJPJS-1gUIQp_cG6FRTub1gQ3&sz=w900"
                                alt="Tin tức và Hoạt động phòng khám Annora Clinic"
                                data-drive-id="1i1I-4Q6xJPJS-1gUIQp_cG6FRTub1gQ3"
                                onerror="handleDriveError(this, 'TIN TUC PHONG KHAM')"
                                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[11px] font-semibold text-annora-600 mb-1">Tin tức &amp; Hoạt động phòng khám</p>
                                <h3 class="card-title-safe text-[13px] sm:text-base font-bold text-slate-800 leading-snug mb-2">Annora Clinic triển khai chương trình khám sức khỏe cộng đồng &amp; doanh nghiệp tại Ngũ Hành Sơn</h3>
                                <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed">Cập nhật lịch làm việc, các hoạt động tư vấn sức khỏe miễn phí và nâng cấp trang thiết bị chẩn đoán mới tại 337 Minh Mạng.</p>
                            </div>
                            <button type="button" onclick="openServiceModal('Tin tức & Hoạt động phòng khám', 'Phòng Khám Đa Khoa Annora Clinic thường xuyên tổ chức các đợt tầm soát sức khỏe định kỳ cho cư dân phường Ngũ Hành Sơn và các doanh nghiệp trên địa bàn TP. Đà Nẵng, đồng thời liên tục cập nhật kỹ thuật cận lâm sàng nhằm mang lại kết quả nhanh và chính xác nhất.')" class="mt-3 text-left text-xs font-semibold text-annora-700 hover:text-annora-500">Đọc tiếp →</button>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- UX BUILDER SECTION 6: HƯỚNG DẪN KHÁCH HÀNG                        -->
        <!-- ================================================================= -->
        <section id="huong-dan-khach-hang" class="py-10 sm:py-12 bg-white">
            <div class="flatsome-wrap">
                <div class="text-center mb-8">
                    <h2 class="flatsome-section-title text-xl sm:text-2xl lg:text-3xl font-bold text-annora-800 uppercase tracking-tight">Hướng dẫn Khách hàng</h2>
                    <p class="mt-3 text-sm text-slate-600 max-w-2xl mx-auto">Thông tin quy trình thăm khám, bảo hiểm y tế và giải đáp thắc mắc giúp quý khách tiết kiệm thời gian.</p>
                </div>

                <!-- Quy trình khám chữa bệnh 4 bước -->
                <div id="quy-trinh-kham" class="mb-9">
                    <h3 class="text-base sm:text-lg font-bold text-annora-700 mb-4">1. Quy trình khám chữa bệnh</h3>
                    <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
                        <div class="bg-annora-50/70 border border-annora-100 rounded-xl p-3.5 sm:p-4">
                            <div class="w-8 h-8 rounded-full bg-annora-600 text-white text-sm font-bold flex items-center justify-center mb-2.5">1</div>
                            <h4 class="card-title-safe text-[13px] sm:text-sm font-bold text-slate-800 mb-1">Đăng ký &amp; Tiếp đón</h4>
                            <p class="text-[11.5px] sm:text-xs text-slate-600">Đặt lịch trước qua hotline 0707.180.294 hoặc đăng ký trực tiếp tại quầy lễ tân tầng 1.</p>
                        </div>
                        <div class="bg-annora-50/70 border border-annora-100 rounded-xl p-3.5 sm:p-4">
                            <div class="w-8 h-8 rounded-full bg-annora-600 text-white text-sm font-bold flex items-center justify-center mb-2.5">2</div>
                            <h4 class="card-title-safe text-[13px] sm:text-sm font-bold text-slate-800 mb-1">Khám lâm sàng</h4>
                            <p class="text-[11.5px] sm:text-xs text-slate-600">Bác sĩ chuyên khoa thăm khám, kiểm tra dấu hiệu sinh tồn và chỉ định cận lâm sàng nếu cần.</p>
                        </div>
                        <div class="bg-annora-50/70 border border-annora-100 rounded-xl p-3.5 sm:p-4">
                            <div class="w-8 h-8 rounded-full bg-annora-600 text-white text-sm font-bold flex items-center justify-center mb-2.5">3</div>
                            <h4 class="card-title-safe text-[13px] sm:text-sm font-bold text-slate-800 mb-1">Cận lâm sàng</h4>
                            <p class="text-[11.5px] sm:text-xs text-slate-600">Thực hiện xét nghiệm, siêu âm hoặc X-quang nhanh gọn ngay tại phòng khám.</p>
                        </div>
                        <div class="bg-annora-50/70 border border-annora-100 rounded-xl p-3.5 sm:p-4">
                            <div class="w-8 h-8 rounded-full bg-annora-600 text-white text-sm font-bold flex items-center justify-center mb-2.5">4</div>
                            <h4 class="card-title-safe text-[13px] sm:text-sm font-bold text-slate-800 mb-1">Kết luận &amp; Nhận thuốc</h4>
                            <p class="text-[11.5px] sm:text-xs text-slate-600">Bác sĩ đọc kết quả, kê đơn, hướng dẫn chăm sóc tại nhà và hẹn lịch tái khám.</p>
                        </div>
                    </div>
                </div>

                <!-- Chính sách BHYT & FAQ -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <!-- Chính sách BHYT & Bảo lãnh viện phí -->
                    <div id="chinh-sach-bhyt" class="lg:col-span-5 bg-slate-50 border border-slate-200 rounded-xl p-5">
                        <h3 class="text-base sm:text-lg font-bold text-annora-700 mb-3">2. Chính sách BHYT &amp; Bảo lãnh viện phí</h3>
                        <ul class="space-y-2.5 text-xs sm:text-sm text-slate-600 leading-relaxed">
                            <li class="flex items-start gap-2">
                                <span class="text-annora-600 font-bold">✓</span>
                                <span>Quý khách vui lòng mang theo CCCD gắn chip hoặc ứng dụng VssID / VNeID và thẻ bảo hiểm sức khỏe (nếu có) khi đến thăm khám.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-annora-600 font-bold">✓</span>
                                <span>Hỗ trợ cung cấp đầy đủ bảng kê chi phí, kết quả xét nghiệm, đơn thuốc và hóa đơn VAT phục vụ hoàn phí bảo hiểm.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <span class="text-annora-600 font-bold">✓</span>
                                <span>Nhân viên quầy bảo hiểm hướng dẫn trực tiếp thủ tục bảo lãnh viện phí nhanh chóng, rõ ràng.</span>
                            </li>
                        </ul>
                    </div>

                    <!-- Câu hỏi thường gặp (FAQ) -->
                    <div id="cau-hoi-thuong-gap" class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-5">
                        <h3 class="text-base sm:text-lg font-bold text-annora-700 mb-3">3. Câu hỏi thường gặp (FAQ)</h3>
                        <div class="divide-y divide-slate-200">
                            <div class="py-2.5">
                                <button type="button" class="faq-btn w-full flex items-center justify-between text-left gap-3 text-xs sm:text-sm font-semibold text-slate-800 hover:text-annora-700">
                                    <span>Phòng Khám Đa Khoa Annora Clinic làm việc vào khung giờ nào?</span>
                                    <svg class="w-4 h-4 flex-shrink-0 text-annora-600 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                                </button>
                                <div class="faq-panel hidden pt-2 text-xs sm:text-sm text-slate-600 leading-relaxed">
                                    Phòng khám làm việc tất cả các ngày trong tuần từ Thứ 2 đến Chủ Nhật (Sáng: 07:30 – 11:30, Chiều: 13:30 – 17:30). Hỗ trợ tư vấn đặt lịch ngoài giờ qua hotline 0707.180.294.
                                </div>
                            </div>
                            <div class="py-2.5">
                                <button type="button" class="faq-btn w-full flex items-center justify-between text-left gap-3 text-xs sm:text-sm font-semibold text-slate-800 hover:text-annora-700">
                                    <span>Tôi có cần đặt lịch hẹn trước khi đến khám không?</span>
                                    <svg class="w-4 h-4 flex-shrink-0 text-annora-600 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                                </button>
                                <div class="faq-panel hidden pt-2 text-xs sm:text-sm text-slate-600 leading-relaxed">
                                    Quý khách có thể đến khám trực tiếp. Tuy nhiên, đặt lịch trước qua form trên website hoặc số 0707.180.294 giúp ưu tiên tiếp đón và giảm thời gian chờ đợi.
                                </div>
                            </div>
                            <div class="py-2.5">
                                <button type="button" class="faq-btn w-full flex items-center justify-between text-left gap-3 text-xs sm:text-sm font-semibold text-slate-800 hover:text-annora-700">
                                    <span>Kết quả xét nghiệm và chẩn đoán hình ảnh có trong bao lâu?</span>
                                    <svg class="w-4 h-4 flex-shrink-0 text-annora-600 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                                </button>
                                <div class="faq-panel hidden pt-2 text-xs sm:text-sm text-slate-600 leading-relaxed">
                                    Kết quả siêu âm và X-quang kỹ thuật số được trả sau 15–20 phút. Các xét nghiệm máu, sinh hóa và nước tiểu cơ bản có kết quả sau khoảng 45–60 phút.
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- UX BUILDER SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ            -->
        <!-- ================================================================= -->
        <section id="form-bao-gia" class="py-10 sm:py-12 bg-annora-50 border-t border-annora-100">
            <div class="flatsome-wrap">
                <div class="bg-white border border-annora-200 rounded-2xl shadow-sm overflow-hidden grid grid-cols-1 lg:grid-cols-12">
                    <!-- Cột thông tin hướng dẫn -->
                    <div class="lg:col-span-5 bg-annora-700 text-white p-6 sm:p-8 flex flex-col justify-between">
                        <div>
                            <h2 class="text-xl sm:text-2xl font-bold mb-3">Form Yêu Cầu Tư Vấn &amp; Báo Giá</h2>
                            <p class="text-sm text-annora-100 leading-relaxed mb-6">Quý khách cần đặt lịch khám chuyên khoa, nhận báo giá gói khám cá nhân hoặc khám sức khỏe doanh nghiệp? Vui lòng để lại thông tin, đội ngũ tư vấn Annora Clinic sẽ liên hệ lại nhanh chóng.</p>
                            <div class="space-y-3 text-sm">
                                <div class="flex items-start gap-3">
                                    <svg class="w-5 h-5 text-annora-200 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                                    <span>337 Minh Mạng, Phường Ngũ Hành Sơn, Tp.Đà Nẵng</span>
                                </div>
                                <div class="flex items-center gap-3">
                                    <svg class="w-5 h-5 text-annora-200 flex-shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                                    <a href="tel:0707180294" class="font-bold text-white hover:underline">Hotline: 0707.180.294</a>
                                </div>
                                <div class="flex items-center gap-3">
                                    <svg class="w-5 h-5 text-annora-200 flex-shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9"/></svg>
                                    <span>Website: annoraclinic.com</span>
                                </div>
                            </div>
                        </div>
                        <p class="mt-6 text-xs text-annora-200">Thông tin của quý khách được bảo mật tuyệt đối theo quy định y tế.</p>
                    </div>

                    <!-- Cột Form nhập liệu -->
                    <div class="lg:col-span-7 p-6 sm:p-8">
                        <form id="quote-request-form" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-name" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="q-name" name="name" type="text" required placeholder="Nhập họ tên quý khách" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-annora-600 focus:ring-2 focus:ring-annora-100">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1">Số điện thoại *</label>
                                    <input id="q-phone" name="phone" type="tel" required placeholder="Ví dụ: 0707.180.294" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-annora-600 focus:ring-2 focus:ring-annora-100">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-service" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1">Dịch vụ / Gói khám quan tâm</label>
                                    <select id="q-service" name="service" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-annora-600 focus:ring-2 focus:ring-annora-100">
                                        <option value="Gói khám sức khỏe tổng quát (Cá nhân)">Gói khám sức khỏe tổng quát (Cá nhân)</option>
                                        <option value="Gói khám sức khỏe tổng quát (Doanh nghiệp)">Gói khám sức khỏe tổng quát (Doanh nghiệp)</option>
                                        <option value="Gói tầm soát Tim mạch & Tiểu đường">Gói tầm soát Tim mạch &amp; Tiểu đường</option>
                                        <option value="Gói tầm soát Nhi khoa & Cơ xương khớp">Gói tầm soát Nhi khoa &amp; Cơ xương khớp</option>
                                        <option value="Khám chuyên khoa Lâm sàng (Nội, Nhi, YHCT, PHCN)">Khám chuyên khoa Lâm sàng</option>
                                        <option value="Siêu âm / X-quang / Xét nghiệm">Siêu âm / X-quang / Xét nghiệm</option>
                                        <option value="Yêu cầu báo giá dịch vụ khác">Yêu cầu báo giá dịch vụ khác</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-date" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1">Ngày dự kiến khám</label>
                                    <input id="q-date" name="date" type="date" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-annora-600 focus:ring-2 focus:ring-annora-100">
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs sm:text-sm font-semibold text-slate-700 mb-1">Nội dung yêu cầu / Câu hỏi chi tiết</label>
                                <textarea id="q-note" name="note" rows="3" placeholder="Mô tả triệu chứng, số lượng nhân sự doanh nghiệp hoặc dịch vụ cần báo giá..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-annora-600 focus:ring-2 focus:ring-annora-100"></textarea>
                            </div>

                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                                <button type="submit" class="px-6 py-2.5 rounded-lg bg-annora-600 hover:bg-annora-700 text-white text-sm font-semibold shadow-sm transition">
                                    Gửi yêu cầu &amp; nhận báo giá
                                </button>
                                <span class="text-xs text-slate-500">Hoặc gọi nhanh: <a href="tel:0707180294" class="font-bold text-annora-700">0707.180.294</a></span>
                            </div>

                            <!-- Thông báo phản hồi inline (không dùng alert) -->
                            <div id="quote-feedback" class="hidden rounded-lg p-3.5 text-xs sm:text-sm font-medium bg-emerald-50 border border-emerald-200 text-emerald-800"></div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- UX BUILDER SECTION 8: GOOGLE MAP & FANPAGE FACEBOOK TRANG CHỦ     -->
        <!-- ================================================================= -->
        <section id="lien-he" class="py-10 sm:py-12 bg-white border-t border-slate-200">
            <div class="flatsome-wrap">
                <div class="text-center mb-8">
                    <h2 class="flatsome-section-title text-xl sm:text-2xl lg:text-3xl font-bold text-annora-800 uppercase tracking-tight">Bản đồ chỉ đường &amp; Fanpage Annora Clinic</h2>
                    <p class="mt-3 text-sm text-slate-600">Địa chỉ: <strong>337 Minh Mạng, Phường Ngũ Hành Sơn, Tp.Đà Nẵng</strong> — Hotline: <strong>0707.180.294</strong></p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                    <!-- Google Map nhúng trực tiếp ra ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                            <h3 class="text-sm font-bold text-annora-800">Bản đồ Google Map – 337 Minh Mạng, Ngũ Hành Sơn, Đà Nẵng</h3>
                            <a href="https://www.google.com/maps/search/?api=1&query=337+Minh+M%E1%BA%A1ng,+Ng%C5%A9+H%C3%A0nh+S%C6%A1n,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-annora-600 hover:underline whitespace-nowrap">Mở bản đồ lớn →</a>
                        </div>
                        <div class="w-full flex-1 min-h-[300px] sm:min-h-[360px] bg-slate-100">
                            <iframe
                                title="Bản đồ Phòng Khám Đa Khoa Annora Clinic 337 Minh Mạng Đà Nẵng"
                                src="https://maps.google.com/maps?q=337%20Minh%20M%E1%BA%A1ng,%20Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[300px] sm:min-h-[360px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen
                            ></iframe>
                        </div>
                    </div>

                    <!-- Fanpage Facebook đưa ra ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                            <h3 class="text-sm font-bold text-annora-800">Fanpage Facebook Annora Clinic</h3>
                            <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-blue-600 hover:underline whitespace-nowrap">Truy cập Fanpage →</a>
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between bg-slate-50/40">
                            <!-- Card Fanpage mô phỏng chuẩn Facebook Page Box (luôn hiển thị sắc nét) -->
                            <div class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm">
                                <div class="relative h-32 bg-annora-800 overflow-hidden">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1-SAGOkHA_SuFtDz7q8hVJBap3uRQ0Uh7&sz=w800"
                                        alt="Ảnh bìa Fanpage Phòng Khám Đa Khoa Annora Clinic"
                                        data-drive-id="1-SAGOkHA_SuFtDz7q8hVJBap3uRQ0Uh7"
                                        onerror="handleDriveError(this, 'ANNORA FANPAGE')"
                                        class="w-full h-full object-cover opacity-90"
                                    >
                                    <div class="absolute inset-0 bg-gradient-to-t from-slate-900/75 via-slate-900/20 to-transparent"></div>
                                    <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                                        <div class="w-12 h-12 rounded-lg bg-white p-1 shadow flex-shrink-0 flex items-center justify-center">
                                            <img
                                                src="https://drive.google.com/thumbnail?id=1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O&sz=w200"
                                                alt="Avatar Fanpage Annora Clinic"
                                                data-drive-id="1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O"
                                                onerror="handleDriveError(this, 'LOGO')"
                                                class="w-full h-full object-contain"
                                            >
                                        </div>
                                        <div class="min-w-0 text-white">
                                            <p class="text-sm font-bold leading-tight truncate">Phòng Khám Đa Khoa Annora Clinic</p>
                                            <p class="text-[11px] text-slate-200">Phòng khám đa khoa • Đà Nẵng</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3.5 space-y-3">
                                    <p class="text-xs text-slate-600 leading-relaxed">Theo dõi Fanpage chính thức của Annora Clinic để cập nhật lịch bác sĩ, kiến thức chăm sóc sức khỏe và các chương trình tầm soát ưu đãi hàng tháng.</p>
                                    <div class="grid grid-cols-2 gap-2">
                                        <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition">
                                            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.77-3.89 1.09 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/></svg>
                                            <span>Theo dõi Trang</span>
                                        </a>
                                        <a href="https://m.me/" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-semibold transition">
                                            <svg class="w-4 h-4 text-[#1877F2] fill-current" viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.14 2 11.25c0 2.91 1.45 5.5 3.72 7.2V22l3.4-1.87c.9.25 1.87.38 2.88.38 5.52 0 10-4.14 10-9.25S17.52 2 12 2zm1.04 12.44l-2.55-2.72-4.97 2.72 5.47-5.8 2.61 2.72 4.91-2.72-5.47 5.8z"/></svg>
                                            <span>Nhắn tin tư vấn</span>
                                        </a>
                                    </div>
                                </div>
                            </div>

                            <!-- Ghi chú tiện dụng cho người dùng gắn link Fanpage thật trên UXBuilder -->
                            <div class="mt-3 p-3 rounded-xl bg-annora-50 border border-annora-100 text-xs text-slate-600 space-y-1">
                                <p class="font-semibold text-annora-800">Kết nối nhanh với Annora Clinic:</p>
                                <p>• Hotline / Zalo: <a href="tel:0707180294" class="font-bold text-annora-700">0707.180.294</a></p>
                                <p>• Địa chỉ: 337 Minh Mạng, P. Ngũ Hành Sơn, Tp.Đà Nẵng</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ===================================================================== -->
    <!-- FOOTER FLATSOME                                                       -->
    <!-- ===================================================================== -->
    <footer class="w-full bg-annora-800 text-slate-200 pt-10 pb-10">
        <div class="flatsome-wrap">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-annora-700">
                <!-- Cột 1: Logo & Giới thiệu -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2.5 bg-white rounded-lg px-2.5 py-1.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O&sz=w300"
                            alt="Logo Annora Clinic"
                            data-drive-id="1eXQo_UFFfj75rZlrR1O4pul3rVuGAv3O"
                            onerror="handleDriveError(this, 'ANNORA')"
                            class="h-8 w-auto object-contain"
                        >
                        <span class="text-xs font-bold text-annora-800">ANNORA CLINIC</span>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">Phòng Khám Đa Khoa Annora Clinic cam kết đồng hành bảo vệ sức khỏe cộng đồng với chuyên môn vững vàng và dịch vụ y tế tận tâm.</p>
                </div>

                <!-- Cột 2: Liên hệ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Thông tin liên hệ</h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-slate-300">
                        <li>Địa chỉ: 337 Minh Mạng, Phường Ngũ Hành Sơn, Tp.Đà Nẵng</li>
                        <li>Điện thoại: <a href="tel:0707180294" class="font-semibold text-white hover:underline">0707.180.294</a></li>
                        <li>Website: <a href="#trang-chu" class="text-annora-200 hover:underline">annoraclinic.com</a></li>
                        <li>Giờ làm việc: 07:30 – 17:30 (Thứ 2 – Chủ Nhật)</li>
                    </ul>
                </div>

                <!-- Cột 3: Chuyên khoa -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Chuyên khoa</h4>
                    <ul class="space-y-1.5 text-xs sm:text-sm text-slate-300">
                        <li><a href="#khoa-noi" class="hover:text-white transition">Khoa Nội tổng quát</a></li>
                        <li><a href="#khoa-nhi" class="hover:text-white transition">Khoa Nhi</a></li>
                        <li><a href="#y-hoc-co-truyen" class="hover:text-white transition">Y học cổ truyền</a></li>
                        <li><a href="#phuc-hoi-chuc-nang" class="hover:text-white transition">Phục hồi chức năng</a></li>
                        <li><a href="#khoa-cap-cuu" class="hover:text-white transition">Khoa Cấp cứu</a></li>
                        <li><a href="#chan-doan-hinh-anh" class="hover:text-white transition">Chẩn đoán hình ảnh &amp; Xét nghiệm</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3">Hỗ trợ khách hàng</h4>
                    <ul class="space-y-1.5 text-xs sm:text-sm text-slate-300">
                        <li><a href="#goi-kham" class="hover:text-white transition">Gói khám &amp; Bảng giá</a></li>
                        <li><a href="#cam-nang-y-khoa" class="hover:text-white transition">Cẩm nang Y khoa</a></li>
                        <li><a href="#quy-trinh-kham" class="hover:text-white transition">Quy trình khám chữa bệnh</a></li>
                        <li><a href="#chinh-sach-bhyt" class="hover:text-white transition">Chính sách BHYT &amp; Bảo lãnh</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-white transition">Form yêu cầu &amp; Báo giá</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
                <p>© 2026 Phòng Khám Đa Khoa Annora Clinic (annoraclinic.com). Bảo lưu mọi quyền.</p>
                <p>337 Minh Mạng, Ngũ Hành Sơn, Tp.Đà Nẵng</p>
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- BỘ NÚT LIÊN HỆ NỔI BẬT: ZALO - FACEBOOK - HOTLINE                     -->
    <!-- Đặt gọn & nổi bật ở góc dưới bên phải cho cả điện thoại và máy tính   -->
    <!-- ===================================================================== -->
    <div aria-label="Liên hệ nhanh" class="fixed right-3 bottom-4 sm:right-4 sm:bottom-6 z-50 flex flex-col items-end gap-2.5 sm:gap-3">
        <!-- Zalo nổi bật -->
        <a href="https://zalo.me/0707180294" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2 bg-gradient-to-r from-[#005CE6] to-[#0084FF] hover:from-[#004EC4] hover:to-[#0073E6] text-white border-2 border-white pl-2 pr-3.5 sm:pl-2.5 sm:pr-4 py-1.5 sm:py-2 rounded-full shadow-[0_6px_18px_rgba(0,104,255,0.45)] transition transform hover:scale-105 active:scale-95 btn-pulse-zalo">
            <span class="w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-white text-[#0068FF] text-[10px] sm:text-[11px] font-extrabold flex items-center justify-center flex-shrink-0 shadow-sm">Zalo</span>
            <span class="text-xs sm:text-[13px] font-bold tracking-tight whitespace-nowrap drop-shadow-sm">Chat Zalo</span>
        </a>

        <!-- Facebook nổi bật -->
        <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2 bg-gradient-to-r from-[#125AD6] to-[#1877F2] hover:from-[#0E4AB3] hover:to-[#1466D1] text-white border-2 border-white pl-2 pr-3.5 sm:pl-2.5 sm:pr-4 py-1.5 sm:py-2 rounded-full shadow-[0_6px_18px_rgba(24,119,242,0.45)] transition transform hover:scale-105 active:scale-95 btn-pulse-fb">
            <span class="w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-white text-[#1877F2] flex items-center justify-center flex-shrink-0 shadow-sm">
                <svg class="w-4 h-4 sm:w-5 sm:h-5 fill-current" viewBox="0 0 24 24"><path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.77-3.89 1.09 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/></svg>
            </span>
            <span class="text-xs sm:text-[13px] font-bold tracking-tight whitespace-nowrap drop-shadow-sm">Facebook</span>
        </a>

        <!-- Hotline nổi bật nhất với hiệu ứng rung chuông & tỏa sáng -->
        <a href="tel:0707180294" class="group flex items-center gap-2 bg-gradient-to-r from-red-600 via-red-500 to-rose-500 hover:from-red-700 hover:to-rose-600 text-white border-2 border-white pl-2 pr-3.5 sm:pl-2.5 sm:pr-4 py-1.5 sm:py-2 rounded-full shadow-[0_8px_22px_rgba(220,38,38,0.55)] transition transform hover:scale-105 active:scale-95 btn-pulse-red">
            <span class="w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-white text-red-600 flex items-center justify-center flex-shrink-0 shadow-sm">
                <svg class="w-4 h-4 sm:w-5 sm:h-5 icon-phone-ring" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
            </span>
            <span class="text-xs sm:text-[13px] font-extrabold tracking-tight whitespace-nowrap drop-shadow-sm">0707.180.294</span>
        </a>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL XEM CHI TIẾT CHUYÊN KHOA / BÀI VIẾT                             -->
    <!-- ===================================================================== -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60">
        <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl overflow-hidden border border-slate-200">
            <div class="px-5 py-4 bg-annora-700 text-white flex items-center justify-between gap-3">
                <h3 id="modal-title" class="text-base font-bold leading-snug">Chi tiết dịch vụ</h3>
                <button id="modal-close" type="button" aria-label="Đóng" class="p-1.5 rounded-lg hover:bg-annora-600 transition">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div class="p-5">
                <p id="modal-body" class="text-sm text-slate-600 leading-relaxed whitespace-pre-line"></p>
                <div class="mt-5 pt-4 border-t border-slate-100 flex flex-wrap items-center justify-end gap-2">
                    <button id="modal-close-btn" type="button" class="px-4 py-2 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-semibold transition">Đóng</button>
                    <a href="#form-bao-gia" onclick="closeServiceModal()" class="px-4 py-2 rounded-lg bg-annora-600 hover:bg-annora-700 text-white text-xs sm:text-sm font-semibold transition">Đặt lịch / Nhận báo giá</a>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- JAVASCRIPT TƯƠNG TÁC (SLIDER 3 GIÂY, MENU, TÌM KIẾM, FORM, FALLBACK)  -->
    <!-- ===================================================================== -->
    <script>
        /**
         * Xử lý dự phòng khi tải ảnh Google Drive:
         * Lần 1 chuyển sang lh3.googleusercontent.com/d/{ID}
         * Lần 2 chuyển sang ảnh placeholder chuẩn để không bị vỡ giao diện
         */
        function handleDriveError(img, label) {
            try {
                const attempt = parseInt(img.dataset.attempt || '0', 10);
                const driveId = img.dataset.driveId;
                if (attempt === 0 && driveId) {
                    img.dataset.attempt = '1';
                    img.src = 'https://lh3.googleusercontent.com/d/' + driveId;
                } else {
                    img.onerror = null;
                    const text = encodeURIComponent(label || 'Annora Clinic');
                    img.src = 'https://placehold.co/800x500/0E8388/FFFFFF?text=' + text;
                }
            } catch (err) {
                img.onerror = null;
            }
        }

        /**
         * Mở & đóng hộp thoại xem chi tiết chuyên khoa / bài viết
         */
        function openServiceModal(title, content) {
            const modal = document.getElementById('detail-modal');
            const titleEl = document.getElementById('modal-title');
            const bodyEl = document.getElementById('modal-body');
            if (!modal || !titleEl || !bodyEl) return;
            titleEl.textContent = title;
            bodyEl.textContent = content;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeServiceModal() {
            const modal = document.getElementById('detail-modal');
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * Chọn nhanh gói khám và cuộn xuống form yêu cầu báo giá
         */
        function selectPackageForQuote(packageName) {
            const selectEl = document.getElementById('q-service');
            const formSection = document.getElementById('form-bao-gia');
            if (selectEl) {
                for (let i = 0; i < selectEl.options.length; i++) {
                    if (selectEl.options[i].value === packageName) {
                        selectEl.selectedIndex = i;
                        break;
                    }
                }
            }
            if (formSection) {
                formSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        document.addEventListener('DOMContentLoaded', function () {
            /* 1. BANNER SLIDER TỰ ĐỘNG TRƯỢT 3 GIÂY (3000ms) */
            try {
                const slides = document.querySelectorAll('#hero-slider .banner-slide');
                const dots = document.querySelectorAll('#hero-slider .banner-dot');
                const prevBtn = document.getElementById('banner-prev');
                const nextBtn = document.getElementById('banner-next');
                let currentSlide = 0;
                let sliderTimer = null;

                function showSlide(index) {
                    if (!slides.length) return;
                    currentSlide = (index + slides.length) % slides.length;
                    slides.forEach((slide, i) => {
                        if (i === currentSlide) {
                            slide.classList.remove('opacity-0', 'z-0');
                            slide.classList.add('opacity-100', 'z-10');
                        } else {
                            slide.classList.remove('opacity-100', 'z-10');
                            slide.classList.add('opacity-0', 'z-0');
                        }
                    });
                    dots.forEach((dot, i) => {
                        if (i === currentSlide) {
                            dot.classList.remove('bg-white/50', 'w-2.5');
                            dot.classList.add('bg-white', 'w-6');
                        } else {
                            dot.classList.remove('bg-white', 'w-6');
                            dot.classList.add('bg-white/50', 'w-2.5');
                        }
                    });
                }

                function startAutoSlide() {
                    clearInterval(sliderTimer);
                    sliderTimer = setInterval(function () {
                        showSlide(currentSlide + 1);
                    }, 3000);
                }

                if (prevBtn) {
                    prevBtn.addEventListener('click', function () {
                        showSlide(currentSlide - 1);
                        startAutoSlide();
                    });
                }
                if (nextBtn) {
                    nextBtn.addEventListener('click', function () {
                        showSlide(currentSlide + 1);
                        startAutoSlide();
                    });
                }
                dots.forEach(function (dot) {
                    dot.addEventListener('click', function () {
                        showSlide(parseInt(dot.dataset.index || '0', 10));
                        startAutoSlide();
                    });
                });

                // Hỗ trợ vuốt cảm ứng trên điện thoại cho slider
                const sliderBox = document.getElementById('hero-slider');
                let touchStartX = 0;
                if (sliderBox) {
                    sliderBox.addEventListener('touchstart', function (e) {
                        touchStartX = e.changedTouches[0].screenX;
                    }, { passive: true });
                    sliderBox.addEventListener('touchend', function (e) {
                        const diff = touchStartX - e.changedTouches[0].screenX;
                        if (Math.abs(diff) > 40) {
                            showSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
                            startAutoSlide();
                        }
                    }, { passive: true });
                }

                showSlide(0);
                startAutoSlide();
            } catch (e) {
                console.error('Slider init error:', e);
            }

            /* 2. MENU DRAWER TRÊN ĐIỆN THOẠI */
            try {
                const openBtn = document.getElementById('mobile-menu-open');
                const closeBtn = document.getElementById('mobile-menu-close');
                const drawer = document.getElementById('mobile-drawer');
                const overlay = document.getElementById('mobile-drawer-overlay');

                function openDrawer() {
                    drawer.classList.remove('-translate-x-full');
                    overlay.classList.remove('hidden');
                }
                function closeDrawer() {
                    drawer.classList.add('-translate-x-full');
                    overlay.classList.add('hidden');
                }

                if (openBtn) openBtn.addEventListener('click', openDrawer);
                if (closeBtn) closeBtn.addEventListener('click', closeDrawer);
                if (overlay) overlay.addEventListener('click', closeDrawer);

                document.querySelectorAll('.mobile-nav-link').forEach(function (link) {
                    link.addEventListener('click', closeDrawer);
                });

                document.querySelectorAll('.mobile-acc-btn').forEach(function (btn) {
                    btn.addEventListener('click', function () {
                        const panel = btn.nextElementSibling;
                        const icon = btn.querySelector('svg');
                        if (panel) panel.classList.toggle('hidden');
                        if (icon) icon.classList.toggle('rotate-180');
                    });
                });
            } catch (e) {
                console.error('Mobile drawer error:', e);
            }

            /* 3. LỌC DANH MỤC BÀI VIẾT TRANG CHỦ */
            try {
                const filterBtns = document.querySelectorAll('.article-filter-btn');
                const articles = document.querySelectorAll('.article-card');

                filterBtns.forEach(function (btn) {
                    btn.addEventListener('click', function () {
                        const cat = btn.dataset.cat;
                        filterBtns.forEach(function (b) {
                            b.classList.remove('bg-annora-600', 'text-white');
                            b.classList.add('bg-white', 'text-slate-700', 'border', 'border-slate-200');
                        });
                        btn.classList.remove('bg-white', 'text-slate-700', 'border', 'border-slate-200');
                        btn.classList.add('bg-annora-600', 'text-white');

                        articles.forEach(function (card) {
                            if (cat === 'all' || card.dataset.category === cat) {
                                card.classList.remove('hidden');
                            } else {
                                card.classList.add('hidden');
                            }
                        });
                    });
                });
            } catch (e) {
                console.error('Article filter error:', e);
            }

            /* 4. ACCORDION FAQ HƯỚNG DẪN KHÁCH HÀNG */
            document.querySelectorAll('.faq-btn').forEach(function (btn) {
                btn.addEventListener('click', function () {
                    const panel = btn.nextElementSibling;
                    const icon = btn.querySelector('svg');
                    if (panel) panel.classList.toggle('hidden');
                    if (icon) icon.classList.toggle('rotate-180');
                });
            });

            /* 5. ĐÓNG MODAL */
            const modalClose = document.getElementById('modal-close');
            const modalCloseBtn = document.getElementById('modal-close-btn');
            const detailModal = document.getElementById('detail-modal');
            if (modalClose) modalClose.addEventListener('click', closeServiceModal);
            if (modalCloseBtn) modalCloseBtn.addEventListener('click', closeServiceModal);
            if (detailModal) {
                detailModal.addEventListener('click', function (e) {
                    if (e.target === detailModal) closeServiceModal();
                });
            }

            /* 6. TÌM KIẾM NHANH TRÊN HEADER */
            try {
                const searchForm = document.getElementById('header-search-form');
                const searchInput = document.getElementById('header-search-input');
                const resultsBox = document.getElementById('search-results-box');
                const items = Array.from(document.querySelectorAll('.searchable-item'));

                function normalizeText(str) {
                    return (str || '')
                        .toLowerCase()
                        .normalize('NFD')
                        .replace(/[\u0300-\u036f]/g, '');
                }

                function performSearch(query) {
                    const q = normalizeText(query.trim());
                    if (!q) {
                        resultsBox.classList.add('hidden');
                        resultsBox.innerHTML = '';
                        return;
                    }
                    const matched = items.filter(function (el) {
                        return normalizeText(el.dataset.title || el.textContent).includes(q);
                    });

                    if (!matched.length) {
                        resultsBox.innerHTML = '<div class="p-3 text-xs text-slate-500">Không tìm thấy dịch vụ phù hợp. Vui lòng liên hệ 0707.180.294 để được tư vấn.</div>';
                    } else {
                        resultsBox.innerHTML = matched.slice(0, 6).map(function (el, idx) {
                            const title = el.dataset.title || 'Dịch vụ Annora Clinic';
                            return '<button type="button" data-match-idx="' + idx + '" class="search-hit w-full text-left px-3.5 py-2.5 text-xs sm:text-sm text-slate-700 hover:bg-annora-50 hover:text-annora-700 transition block">' + title + '</button>';
                        }).join('');

                        resultsBox.querySelectorAll('.search-hit').forEach(function (btn, idx) {
                            btn.addEventListener('click', function () {
                                const target = matched[idx];
                                resultsBox.classList.add('hidden');
                                if (target) {
                                    target.scrollIntoView({ behavior: 'smooth', block: 'center' });
                                }
                            });
                        });
                    }
                    resultsBox.classList.remove('hidden');
                }

                if (searchInput) {
                    searchInput.addEventListener('input', function () {
                        performSearch(searchInput.value);
                    });
                }
                if (searchForm) {
                    searchForm.addEventListener('submit', function (e) {
                        e.preventDefault();
                        performSearch(searchInput.value);
                    });
                }
                document.addEventListener('click', function (e) {
                    if (resultsBox && !searchForm.contains(e.target) && !resultsBox.contains(e.target)) {
                        resultsBox.classList.add('hidden');
                    }
                });
            } catch (e) {
                console.error('Search error:', e);
            }

            /* 7. XỬ LÝ FORM YÊU CẦU & BÁO GIÁ (KHÔNG DÙNG ALERT) */
            const quoteForm = document.getElementById('quote-request-form');
            const quoteFeedback = document.getElementById('quote-feedback');
            if (quoteForm && quoteFeedback) {
                quoteForm.addEventListener('submit', function (e) {
                    e.preventDefault();
                    const name = document.getElementById('q-name').value.trim();
                    const phone = document.getElementById('q-phone').value.trim();
                    const service = document.getElementById('q-service').value;
                    if (!name || !phone) {
                        quoteFeedback.textContent = 'Vui lòng nhập đầy đủ họ tên và số điện thoại để Annora Clinic liên hệ lại.';
                        quoteFeedback.className = 'rounded-lg p-3.5 text-xs sm:text-sm font-medium bg-amber-50 border border-amber-200 text-amber-800';
                        quoteFeedback.classList.remove('hidden');
                        return;
                    }
                    quoteFeedback.textContent = 'Cảm ơn ' + name + '! Yêu cầu báo giá "' + service + '" của bạn đã được ghi nhận. Nhân viên Annora Clinic sẽ gọi lại qua số ' + phone + ' trong thời gian sớm nhất.';
                    quoteFeedback.className = 'rounded-lg p-3.5 text-xs sm:text-sm font-medium bg-emerald-50 border border-emerald-200 text-emerald-800';
                    quoteFeedback.classList.remove('hidden');
                    quoteForm.reset();
                });
            }
        });
    </script>
</body>
</html>

<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>LK GROUP - Tư Vấn Nông Học, Farm Bền Vững & Chuỗi Giá Trị Trầm Hương Việt Nam</title>
    <meta name="description" content="LK GROUP (lkgroup.com) chuyên tư vấn nông học, trồng cây ngắn ngày & dài ngày, đầu tư farm nông lâm nghiệp bền vững và phát triển chuỗi giá trị trầm hương Việt Nam.">

    <!-- Meta Thumbnail khi chia sẻ link trang web (sử dụng Logo LK GROUP) -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="LK GROUP">
    <meta property="og:url" content="https://lkgroup.com">
    <meta property="og:title" content="LK GROUP - Tư Vấn Nông Học, Đầu Tư Farm & Chuỗi Giá Trị Trầm Hương Việt Nam">
    <meta property="og:description" content="Chuyên tư vấn nông học, trồng cây ngắn & dài ngày, đầu tư farm nông lâm nghiệp bền vững, phát triển chuỗi giá trị trầm hương Việt Nam. Hotline: 0984.113.366">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w1000">
    <meta property="og:image:alt" content="Logo LK GROUP">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="LK GROUP - Nông Lâm Nghiệp Bền Vững & Trầm Hương Việt Nam">
    <meta name="twitter:description" content="Tư vấn nông học, phát triển farm bền vững và chuỗi giá trị trầm hương Việt Nam.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w1000">

    <!-- Favicon từ Logo LK GROUP -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w200">

    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        // Bảng màu thương hiệu theo tông Logo Nông Lâm & Trầm Hương LK Group
                        lk: {
                            green: '#14532D',       // Xanh rừng sâu chủ đạo
                            greenLight: '#1E6F42',  // Xanh lá nông học sáng hơn cho hover
                            greenSoft: '#F2F7F3',   // Nền xanh nhạt Flatsome
                            gold: '#B6812E',        // Vàng nâu trầm hương điểm nhấn
                            goldLight: '#D4A14B',   // Vàng sáng tinh tế
                            dark: '#1C2420',        // Chữ tiêu đề đậm dễ đọc
                            muted: '#526058',       // Chữ nội dung phụ
                            border: '#E2E9E4'       // Viền mảnh kiểu Flatsome
                        }
                    }
                }
            }
        }
    </script>

    <!-- CSS tùy chỉnh cho bố cục Flatsome chuẩn 95% trên desktop & chống tràn viền tuyệt đối -->
    <style>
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
            color: #1C2420;
            background-color: #FFFFFF;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện: 94% trên điện thoại, đúng 95% trên máy tính */
        .lk-container {
            width: 94%;
            max-width: 94%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .lk-container {
                width: 95%;
                max-width: 95%;
            }
        }

        /* Đường gạch chân tiêu đề đặc trưng Flatsome UX Builder */
        .flatsome-heading {
            position: relative;
            display: inline-block;
            padding-bottom: 10px;
        }
        .flatsome-heading::after {
            content: '';
            position: absolute;
            left: 50%;
            bottom: 0;
            transform: translateX(-50%);
            width: 64px;
            height: 3px;
            background: linear-gradient(90deg, #14532D, #B6812E);
            border-radius: 999px;
        }
        .flatsome-heading-left::after {
            left: 0;
            transform: none;
        }

        /* Dropdown menu Flatsome mượt trên máy tính */
        .nav-item {
            position: relative;
        }
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-item:hover > .nav-dropdown,
        .nav-item:focus-within > .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Banner 2 slide đồng nhất tuyệt đối kích thước bằng CSS Grid chồng lớp */
        .banner-stack {
            display: grid;
            grid-template-columns: 1fr;
            width: 100%;
            position: relative;
            overflow: hidden;
        }
        .banner-slide {
            grid-area: 1 / 1;
            width: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.7s ease-in-out, visibility 0.7s ease-in-out;
            position: relative;
        }
        .banner-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Hiệu ứng thẻ Flatsome nhẹ nhàng */
        .flatsome-card {
            transition: transform 0.25s ease, box-shadow 0.25s ease;
        }
        .flatsome-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 24px -8px rgba(20, 83, 45, 0.14);
        }

        /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.45); }
            70% { box-shadow: 0 0 0 12px rgba(220, 38, 38, 0); }
            100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
        }
        .hotline-pulse {
            animation: softPulse 2s infinite;
        }

        /* Đảm bảo ảnh và iframe không bao giờ vượt khung */
        img, iframe {
            max-width: 100%;
        }
    </style>
</head>
<body class="bg-white text-lk-dark antialiased">

    <!-- ===================================================================== -->
    <!-- HEADER: PHONG CÁCH FLATSOME GỌN GÀNG, LOGO NHỎ GỌN, KHÔNG NÚT GỌI NGAY -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-lk-border shadow-sm w-full">
        <div class="lk-container py-2.5 lg:py-3 flex items-center justify-between gap-2 lg:gap-4">
            <!-- Logo LK GROUP chỉnh gọn nhỏ lại -->
            <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group focus:outline-none">
                <img
                    src="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w400"
                    data-fallback="https://lh3.googleusercontent.com/d/1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp"
                    alt="Logo LK GROUP"
                    class="h-8 sm:h-9 lg:h-10 w-auto object-contain rounded"
                    onerror="handleImgError(this, 'LK+GROUP')"
                >
                <div class="leading-tight hidden sm:block">
                    <div class="text-xs lg:text-sm font-extrabold tracking-tight text-lk-green group-hover:text-lk-gold transition-colors whitespace-nowrap">LK GROUP</div>
                    <div class="text-[10px] font-medium text-lk-muted whitespace-nowrap">lkgroup.com</div>
                </div>
            </a>

            <!-- Menu Desktop: Chữ nhỏ gọn, từng tên danh mục KHÔNG xuống dòng, nằm trên 1 hàng đẹp mắt -->
            <nav aria-label="Danh mục chính" class="hidden lg:flex flex-wrap items-center justify-end gap-x-1.5 xl:gap-x-3 gap-y-1 flex-1 min-w-0">
                <!-- 1. Trang chủ -->
                <div class="nav-item">
                    <a href="#trang-chu" class="inline-block px-1.5 xl:px-2 py-1.5 text-[11px] xl:text-[12px] 2xl:text-[13px] font-semibold text-lk-green hover:text-lk-gold transition-colors whitespace-nowrap rounded-md">
                        Trang chủ
                    </a>
                </div>

                <!-- 2. Về LK Group -->
                <div class="nav-item">
                    <a href="#ve-lk-group" class="inline-flex items-center gap-0.5 px-1.5 xl:px-2 py-1.5 text-[11px] xl:text-[12px] 2xl:text-[13px] font-semibold text-lk-dark hover:text-lk-green transition-colors whitespace-nowrap rounded-md">
                        <span>Về LK Group</span>
                        <svg class="w-3 h-3 opacity-60 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1.5 w-64 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#ve-lk-group" onclick="switchAboutTab('overview')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Tổng quan & Lịch sử hình thành</a>
                            <a href="#ve-lk-group" onclick="switchAboutTab('vision')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Tầm nhìn – Sứ mệnh – Giá trị cốt lõi</a>
                            <a href="#ve-lk-group" onclick="switchAboutTab('team')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Ban lãnh đạo & Đội ngũ chuyên gia nông học</a>
                            <a href="#ve-lk-group" onclick="switchAboutTab('certs')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Năng lực & Chứng nhận</a>
                        </div>
                    </div>
                </div>

                <!-- 3. Lĩnh vực hoạt động -->
                <div class="nav-item">
                    <a href="#linh-vuc" class="inline-flex items-center gap-0.5 px-1.5 xl:px-2 py-1.5 text-[11px] xl:text-[12px] 2xl:text-[13px] font-semibold text-lk-dark hover:text-lk-green transition-colors whitespace-nowrap rounded-md">
                        <span>Lĩnh vực hoạt động</span>
                        <svg class="w-3 h-3 opacity-60 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1.5 w-72 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#linh-vuc" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Tư vấn nông học chuyên sâu</a>
                            <a href="#linh-vuc" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Phát triển cây trồng ngắn ngày</a>
                            <a href="#linh-vuc" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Phát triển cây trồng dài ngày & Lâm nghiệp</a>
                            <a href="#linh-vuc" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Đầu tư & Quản lý Farm bền vững</a>
                        </div>
                    </div>
                </div>

                <!-- 4. Chuỗi giá trị Trầm hương Việt Nam -->
                <div class="nav-item">
                    <a href="#tram-huong" class="inline-flex items-center gap-0.5 px-1.5 xl:px-2 py-1.5 text-[11px] xl:text-[12px] 2xl:text-[13px] font-semibold text-lk-dark hover:text-lk-green transition-colors whitespace-nowrap rounded-md">
                        <span>Chuỗi giá trị Trầm hương Việt Nam</span>
                        <svg class="w-3 h-3 opacity-60 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1.5 w-64 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Quy hoạch & Phát triển vùng nguyên liệu Dó Bầu</a>
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Công nghệ tạo trầm sinh học</a>
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Thu hoạch & Chế biến sâu</a>
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Thương mại hóa & Xuất khẩu</a>
                            <a href="#tram-huong" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Hợp tác đầu tư & Bao tiêu sản phẩm</a>
                        </div>
                    </div>
                </div>

                <!-- 5. Hệ thống Farm & Chi nhánh -->
                <div class="nav-item">
                    <a href="#he-thong-farm" class="inline-flex items-center gap-0.5 px-1.5 xl:px-2 py-1.5 text-[11px] xl:text-[12px] 2xl:text-[13px] font-semibold text-lk-dark hover:text-lk-green transition-colors whitespace-nowrap rounded-md">
                        <span>Hệ thống Farm & Chi nhánh</span>
                        <svg class="w-3 h-3 opacity-60 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute left-0 top-full pt-1.5 w-56 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Đắk Lắk</a>
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Khánh Hòa</a>
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Đà Nẵng</a>
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Quảng Trị</a>
                            <a href="#he-thong-farm" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">LK Hà Tĩnh</a>
                        </div>
                    </div>
                </div>

                <!-- 6. Dự án & Cơ hội đầu tư -->
                <div class="nav-item">
                    <a href="#du-an-dau-tu" class="inline-flex items-center gap-0.5 px-1.5 xl:px-2 py-1.5 text-[11px] xl:text-[12px] 2xl:text-[13px] font-semibold text-lk-dark hover:text-lk-green transition-colors whitespace-nowrap rounded-md">
                        <span>Dự án & Cơ hội đầu tư</span>
                        <svg class="w-3 h-3 opacity-60 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute right-0 top-full pt-1.5 w-64 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#san-pham" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Sản phẩm & Gói đầu tư ưu đãi</a>
                            <a href="#du-an-dau-tu" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Danh mục dự án đang triển khai</a>
                            <a href="#du-an-dau-tu" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Mô hình hợp tác đầu tư Farm</a>
                            <a href="#du-an-dau-tu" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Chính sách & Cam kết</a>
                        </div>
                    </div>
                </div>

                <!-- 7. Tin tức & Kiến thức nông lâm -->
                <div class="nav-item">
                    <a href="#tin-tuc" class="inline-flex items-center gap-0.5 px-1.5 xl:px-2 py-1.5 text-[11px] xl:text-[12px] 2xl:text-[13px] font-semibold text-lk-dark hover:text-lk-green transition-colors whitespace-nowrap rounded-md">
                        <span>Tin tức & Kiến thức nông lâm</span>
                        <svg class="w-3 h-3 opacity-60 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                    </a>
                    <div class="nav-dropdown absolute right-0 top-full pt-1.5 w-64 z-50">
                        <div class="bg-white border border-lk-border rounded-lg shadow-lg py-1.5 text-xs">
                            <a href="#tin-tuc" onclick="filterPosts('lk-news')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Tin tức LK Group</a>
                            <a href="#tin-tuc" onclick="filterPosts('agronomy')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Cẩm nang nông học</a>
                            <a href="#tin-tuc" onclick="filterPosts('agarwood')" class="block px-4 py-2 text-lk-dark hover:bg-lk-greenSoft hover:text-lk-green transition-colors">Văn hóa & Thị trường Trầm hương</a>
                        </div>
                    </div>
                </div>

                <!-- 8. Liên hệ -->
                <div class="nav-item">
                    <a href="#lien-he" class="inline-block px-1.5 xl:px-2 py-1.5 text-[11px] xl:text-[12px] 2xl:text-[13px] font-semibold text-lk-dark hover:text-lk-green transition-colors whitespace-nowrap rounded-md">
                        Liên hệ
                    </a>
                </div>
            </nav>

            <!-- Nút Mở Menu Mobile (Chỉ hiển thị dưới 1024px) -->
            <button
                id="mobile-menu-btn"
                type="button"
                aria-label="Mở danh mục"
                class="lg:hidden inline-flex items-center justify-center p-2.5 rounded-lg border border-lk-border text-lk-green hover:bg-lk-greenSoft focus:outline-none"
            >
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                </svg>
            </button>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- DRAWER MENU MOBILE: ĐẸP, GỌN, DỄ CHẠM, CÓ DANH MỤC CON XỔ XUỐNG       -->
    <!-- ===================================================================== -->
    <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[84%] max-w-sm bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-4 py-3 border-b border-lk-border bg-lk-greenSoft">
            <div class="flex items-center gap-2">
                <img
                    src="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w300"
                    data-fallback="https://lh3.googleusercontent.com/d/1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp"
                    alt="Logo LK GROUP"
                    class="h-8 w-auto object-contain rounded"
                    onerror="handleImgError(this, 'LK')"
                >
                <div>
                    <div class="text-sm font-extrabold text-lk-green">LK GROUP</div>
                    <div class="text-[11px] text-lk-muted">lkgroup.com</div>
                </div>
            </div>
            <button id="close-mobile-menu" type="button" aria-label="Đóng danh mục" class="p-2 rounded-lg text-lk-dark hover:bg-white">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>

        <div class="overflow-y-auto flex-1 divide-y divide-lk-border text-sm">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-lk-green hover:bg-lk-greenSoft">1. Trang chủ</a>

            <!-- Mobile accordion: Về LK Group -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-about')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-lk-dark hover:bg-lk-greenSoft text-left">
                    <span>2. Về LK Group</span>
                    <svg class="w-4 h-4 text-lk-muted" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="sub-about" class="hidden bg-lk-greenSoft/60 px-6 py-2 space-y-2 text-xs text-lk-muted">
                    <a href="#ve-lk-group" onclick="switchAboutTab('overview'); closeMobileMenu();" class="block py-1 hover:text-lk-green">• Tổng quan & Lịch sử hình thành</a>
                    <a href="#ve-lk-group" onclick="switchAboutTab('vision'); closeMobileMenu();" class="block py-1 hover:text-lk-green">• Tầm nhìn – Sứ mệnh – Giá trị cốt lõi</a>
                    <a href="#ve-lk-group" onclick="switchAboutTab('team'); closeMobileMenu();" class="block py-1 hover:text-lk-green">• Ban lãnh đạo & Đội ngũ chuyên gia</a>
                    <a href="#ve-lk-group" onclick="switchAboutTab('certs'); closeMobileMenu();" class="block py-1 hover:text-lk-green">• Năng lực & Chứng nhận</a>
                </div>
            </div>

            <!-- Mobile accordion: Lĩnh vực hoạt động -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-fields')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-lk-dark hover:bg-lk-greenSoft text-left">
                    <span>3. Lĩnh vực hoạt động</span>
                    <svg class="w-4 h-4 text-lk-muted" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="sub-fields" class="hidden bg-lk-greenSoft/60 px-6 py-2 space-y-2 text-xs text-lk-muted">
                    <a href="#linh-vuc" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Tư vấn nông học chuyên sâu</a>
                    <a href="#linh-vuc" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Phát triển cây trồng ngắn ngày</a>
                    <a href="#linh-vuc" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Phát triển cây trồng dài ngày & Lâm nghiệp</a>
                    <a href="#linh-vuc" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Đầu tư & Quản lý Farm bền vững</a>
                </div>
            </div>

            <!-- Mobile accordion: Trầm hương -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-agarwood')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-lk-dark hover:bg-lk-greenSoft text-left">
                    <span>4. Chuỗi giá trị Trầm hương Việt Nam</span>
                    <svg class="w-4 h-4 text-lk-muted" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="sub-agarwood" class="hidden bg-lk-greenSoft/60 px-6 py-2 space-y-2 text-xs text-lk-muted">
                    <a href="#tram-huong" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Quy hoạch vùng nguyên liệu Dó Bầu</a>
                    <a href="#tram-huong" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Công nghệ tạo trầm sinh học</a>
                    <a href="#tram-huong" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Thu hoạch & Chế biến sâu</a>
                    <a href="#tram-huong" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Thương mại hóa & Xuất khẩu</a>
                    <a href="#tram-huong" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Hợp tác đầu tư & Bao tiêu sản phẩm</a>
                </div>
            </div>

            <!-- Mobile accordion: Hệ thống Farm -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-farms')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-lk-dark hover:bg-lk-greenSoft text-left">
                    <span>5. Hệ thống Farm & Chi nhánh</span>
                    <svg class="w-4 h-4 text-lk-muted" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="sub-farms" class="hidden bg-lk-greenSoft/60 px-6 py-2 space-y-2 text-xs text-lk-muted">
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• LK Đắk Lắk</a>
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• LK Khánh Hòa</a>
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• LK Đà Nẵng</a>
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• LK Quảng Trị</a>
                    <a href="#he-thong-farm" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• LK Hà Tĩnh</a>
                </div>
            </div>

            <!-- Mobile accordion: Dự án -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-projects')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-lk-dark hover:bg-lk-greenSoft text-left">
                    <span>6. Dự án & Cơ hội đầu tư</span>
                    <svg class="w-4 h-4 text-lk-muted" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="sub-projects" class="hidden bg-lk-greenSoft/60 px-6 py-2 space-y-2 text-xs text-lk-muted">
                    <a href="#san-pham" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Sản phẩm & Gói đầu tư</a>
                    <a href="#du-an-dau-tu" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Danh mục dự án đang triển khai</a>
                    <a href="#du-an-dau-tu" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Mô hình hợp tác đầu tư Farm</a>
                    <a href="#du-an-dau-tu" onclick="closeMobileMenu()" class="block py-1 hover:text-lk-green">• Chính sách & Cam kết</a>
                </div>
            </div>

            <!-- Mobile accordion: Tin tức -->
            <div>
                <button type="button" onclick="toggleMobileSub('sub-news')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-lk-dark hover:bg-lk-greenSoft text-left">
                    <span>7. Tin tức & Kiến thức nông lâm</span>
                    <svg class="w-4 h-4 text-lk-muted" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="sub-news" class="hidden bg-lk-greenSoft/60 px-6 py-2 space-y-2 text-xs text-lk-muted">
                    <a href="#tin-tuc" onclick="filterPosts('lk-news'); closeMobileMenu();" class="block py-1 hover:text-lk-green">• Tin tức LK Group</a>
                    <a href="#tin-tuc" onclick="filterPosts('agronomy'); closeMobileMenu();" class="block py-1 hover:text-lk-green">• Cẩm nang nông học</a>
                    <a href="#tin-tuc" onclick="filterPosts('agarwood'); closeMobileMenu();" class="block py-1 hover:text-lk-green">• Văn hóa & Thị trường Trầm hương</a>
                </div>
            </div>

            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-lk-dark hover:bg-lk-greenSoft">8. Liên hệ & Báo giá</a>
        </div>

        <div class="p-4 border-t border-lk-border bg-lk-greenSoft text-xs text-lk-muted space-y-1">
            <p class="font-semibold text-lk-green">Hotline: 0984.113.366</p>
            <p>668 Đường Trường Sơn, P. Hải Vân, TP. Đà Nẵng</p>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- MỤC 1: TRANG CHỦ - 2 ẢNH BANNER TỰ TRƯỢT KÍCH THƯỚC BẰNG NHAU         -->
    <!-- Hình ảnh và chữ nằm gọn hoàn toàn trong banner, cách xa viền an toàn  -->
    <!-- ===================================================================== -->
    <main id="trang-chu" class="w-full">
        <section class="w-full bg-lk-greenSoft py-3 sm:py-4 lg:py-5">
            <div class="lk-container">
                <div id="hero-slider" class="banner-stack rounded-2xl shadow-md bg-lk-green">

                    <!-- BANNER 1 -->
                    <div class="banner-slide active min-h-[340px] sm:min-h-[410px] md:min-h-[460px] lg:min-h-[500px] flex items-center">
                        <!-- Ảnh nền công ty 1 -->
                        <img
                            src="https://drive.google.com/thumbnail?id=1PZIS1thylloRZXuw_vI3wgoicuttKtHo&sz=w1600"
                            data-fallback="https://lh3.googleusercontent.com/d/1PZIS1thylloRZXuw_vI3wgoicuttKtHo"
                            alt="LK GROUP Nông lâm nghiệp bền vững"
                            class="absolute inset-0 w-full h-full object-cover"
                            onerror="handleImgError(this, 'LK+GROUP+NONG+LAM+NGHIEP')"
                        >
                        <!-- Lớp phủ gradient đảm bảo chữ nổi bật sắc nét -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#0F3D22]/90 via-[#14532D]/78 to-[#14532D]/45"></div>

                        <!-- Vùng chữ cách xa hoàn toàn viền banner (px-10 sm:px-14 md:px-20 lg:px-24) -->
                        <div class="relative z-10 w-full px-10 sm:px-14 md:px-20 lg:px-24 py-10 sm:py-12 md:py-16">
                            <div class="max-w-2xl text-white">
                                <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-lk-goldLight mb-2 sm:mb-3">
                                    LK GROUP • LKGROUP.COM
                                </p>
                                <h1 class="text-xl sm:text-2xl md:text-4xl lg:text-[42px] font-extrabold leading-snug mb-3 sm:mb-4">
                                    Tư Vấn Nông Học & Đầu Tư Farm Nông Lâm Nghiệp Bền Vững
                                </h1>
                                <p class="text-xs sm:text-sm md:text-base text-white/90 leading-relaxed mb-5 sm:mb-7">
                                    Đồng hành quy hoạch vùng trồng cây ngắn ngày thu hồi vốn nhanh, phát triển cây dài ngày, lâm nghiệp kinh tế và tối ưu hệ sinh thái nông lâm kết hợp trên toàn quốc.
                                </p>
                                <div class="flex flex-wrap items-center gap-3">
                                    <a href="#lien-he" class="inline-flex items-center justify-center px-5 py-2.5 sm:px-6 sm:py-3 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white font-semibold text-xs sm:text-sm transition-colors shadow">
                                        Nhận tư vấn & báo giá
                                    </a>
                                    <a href="#linh-vuc" class="inline-flex items-center justify-center px-5 py-2.5 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-xs sm:text-sm transition-colors">
                                        Xem lĩnh vực hoạt động
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 (Cấu trúc và chiều cao đồng nhất 100% với Banner 1) -->
                    <div class="banner-slide min-h-[340px] sm:min-h-[410px] md:min-h-[460px] lg:min-h-[500px] flex items-center">
                        <!-- Ảnh nền công ty 2 -->
                        <img
                            src="https://drive.google.com/thumbnail?id=18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM&sz=w1600"
                            data-fallback="https://lh3.googleusercontent.com/d/18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM"
                            alt="Chuỗi giá trị Trầm hương Việt Nam LK GROUP"
                            class="absolute inset-0 w-full h-full object-cover"
                            onerror="handleImgError(this, 'CHUOI+GIA+TRI+TRAM+HUONG')"
                        >
                        <div class="absolute inset-0 bg-gradient-to-r from-[#1A2E20]/90 via-[#14532D]/80 to-[#6B4A1B]/50"></div>

                        <!-- Vùng chữ cách xa viền ảnh banner, hiển thị trọn vẹn trên điện thoại & máy tính -->
                        <div class="relative z-10 w-full px-10 sm:px-14 md:px-20 lg:px-24 py-10 sm:py-12 md:py-16">
                            <div class="max-w-2xl text-white">
                                <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-lk-goldLight mb-2 sm:mb-3">
                                    CHUỖI GIÁ TRỊ TRẦM HƯƠNG VIỆT NAM
                                </p>
                                <h2 class="text-xl sm:text-2xl md:text-4xl lg:text-[42px] font-extrabold leading-snug mb-3 sm:mb-4">
                                    Kiến Tạo Vùng Nguyên Liệu Dó Bầu & Công Nghệ Tạo Trầm Sinh Học
                                </h2>
                                <p class="text-xs sm:text-sm md:text-base text-white/90 leading-relaxed mb-5 sm:mb-7">
                                    Khép kín từ chọn giống Dó Bầu, cấy tạo trầm sinh học chuẩn sạch, chế biến sâu tinh hoa trầm Việt đến hợp tác đầu tư và bao tiêu đầu ra xuất khẩu bền vững.
                                </p>
                                <div class="flex flex-wrap items-center gap-3">
                                    <a href="#tram-huong" class="inline-flex items-center justify-center px-5 py-2.5 sm:px-6 sm:py-3 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white font-semibold text-xs sm:text-sm transition-colors shadow">
                                        Khám phá chuỗi giá trị
                                    </a>
                                    <a href="#du-an-dau-tu" class="inline-flex items-center justify-center px-5 py-2.5 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-xs sm:text-sm transition-colors">
                                        Cơ hội đầu tư Farm
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút chuyển trái/phải gọn gàng sát viền ngoài vùng chữ -->
                    <button id="banner-prev" type="button" aria-label="Banner trước" class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-lk-gold text-white flex items-center justify-center transition-colors focus:outline-none">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/></svg>
                    </button>
                    <button id="banner-next" type="button" aria-label="Banner tiếp theo" class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-lk-gold text-white flex items-center justify-center transition-colors focus:outline-none">
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg>
                    </button>

                    <!-- Chấm chỉ báo 2 banner -->
                    <div class="absolute bottom-3 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" class="banner-dot w-7 h-2 rounded-full bg-lk-gold transition-all" aria-label="Chuyển banner 1"></button>
                        <button type="button" onclick="goToSlide(1)" class="banner-dot w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all" aria-label="Chuyển banner 2"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- MỤC 2: VỀ LK GROUP (BỐ CỤC 2 CỘT + TAB FLATSOME DỄ TÁI TẠO)           -->
        <!-- ===================================================================== -->
        <section id="ve-lk-group" class="py-12 lg:py-16 bg-white">
            <div class="lk-container">
                <div class="text-center mb-8 lg:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Về LK Group
                    </h2>
                    <p class="mt-3 text-sm sm:text-base text-lk-muted max-w-3xl mx-auto">
                        Đơn vị tiên phong trong tư vấn nông học chuyên sâu, xây dựng mô hình nông lâm nghiệp kết hợp và nâng tầm chuỗi giá trị trầm hương Việt Nam.
                    </p>
                </div>

                <!-- Thanh chọn 4 mục con của Về LK Group -->
                <div class="flex flex-wrap justify-center gap-2 mb-8">
                    <button type="button" onclick="switchAboutTab('overview')" id="tab-btn-overview" class="about-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-green text-white transition-colors">
                        Tổng quan & Lịch sử hình thành
                    </button>
                    <button type="button" onclick="switchAboutTab('vision')" id="tab-btn-vision" class="about-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-greenSoft text-lk-dark hover:bg-lk-border transition-colors">
                        Tầm nhìn – Sứ mệnh – Giá trị cốt lõi
                    </button>
                    <button type="button" onclick="switchAboutTab('team')" id="tab-btn-team" class="about-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-greenSoft text-lk-dark hover:bg-lk-border transition-colors">
                        Ban lãnh đạo & Đội ngũ chuyên gia
                    </button>
                    <button type="button" onclick="switchAboutTab('certs')" id="tab-btn-certs" class="about-tab-btn px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-greenSoft text-lk-dark hover:bg-lk-border transition-colors">
                        Năng lực & Chứng nhận
                    </button>
                </div>

                <!-- Khối nội dung 2 cột kiểu Flatsome -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-center">
                    <!-- Cột trái: Nội dung chi tiết theo tab -->
                    <div class="lg:col-span-7 bg-lk-greenSoft/70 border border-lk-border rounded-2xl p-5 sm:p-7">
                        <!-- Tab 1: Tổng quan & Lịch sử hình thành -->
                        <div id="about-panel-overview" class="about-panel space-y-4">
                            <h3 class="text-lg sm:text-xl font-bold text-lk-green">Hành trình phát triển của LK Group</h3>
                            <p class="text-sm sm:text-[15px] text-lk-muted leading-relaxed">
                                Khởi nguồn từ tâm huyết nâng cao giá trị đất nông lâm nghiệp Việt Nam, <strong>LK GROUP</strong> từng bước xây dựng hệ sinh thái khép kín kết hợp giữa khoa học nông học hiện đại, mô hình lấy ngắn nuôi dài và phát triển vùng nguyên liệu Dó Bầu tạo trầm hương chất lượng cao.
                            </p>
                            <p class="text-sm sm:text-[15px] text-lk-muted leading-relaxed">
                                Với trụ sở điều phối tại TP. Đà Nẵng cùng mạng lưới farm và chi nhánh trải dài từ Hà Tĩnh, Quảng Trị, Khánh Hòa đến Tây Nguyên (Đắk Lắk), LK Group đồng hành cùng nhà đầu tư và nhà nông kiến tạo những trang trại xanh mang lại dòng tiền bền vững.
                            </p>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                                <div class="bg-white rounded-xl p-3 border border-lk-border text-center">
                                    <div class="text-lg sm:text-xl font-extrabold text-lk-green">05+</div>
                                    <div class="text-xs text-lk-muted mt-0.5">Hệ thống Farm & Chi nhánh</div>
                                </div>
                                <div class="bg-white rounded-xl p-3 border border-lk-border text-center">
                                    <div class="text-lg sm:text-xl font-extrabold text-lk-gold">1.200+ ha</div>
                                    <div class="text-xs text-lk-muted mt-0.5">Quy hoạch & Canh tác</div>
                                </div>
                                <div class="bg-white rounded-xl p-3 border border-lk-border text-center">
                                    <div class="text-lg sm:text-xl font-extrabold text-lk-green">50+</div>
                                    <div class="text-xs text-lk-muted mt-0.5">Kỹ sư & Chuyên gia</div>
                                </div>
                                <div class="bg-white rounded-xl p-3 border border-lk-border text-center">
                                    <div class="text-lg sm:text-xl font-extrabold text-lk-gold">100%</div>
                                    <div class="text-xs text-lk-muted mt-0.5">Canh tác sinh học sạch</div>
                                </div>
                            </div>
                        </div>

                        <!-- Tab 2: Tầm nhìn - Sứ mệnh - Giá trị cốt lõi -->
                        <div id="about-panel-vision" class="about-panel hidden space-y-4">
                            <h3 class="text-lg sm:text-xl font-bold text-lk-green">Cam kết phát triển nông lâm nghiệp bền vững</h3>
                            <div class="space-y-3 text-sm sm:text-[15px]">
                                <div class="bg-white rounded-xl p-4 border border-lk-border">
                                    <div class="font-bold text-lk-green mb-1">Tầm nhìn</div>
                                    <p class="text-lk-muted leading-relaxed">Trở thành tập đoàn hàng đầu Việt Nam trong lĩnh vực tư vấn nông học, quản lý farm nông lâm kết hợp và phát triển chuỗi giá trị trầm hương xuất khẩu đạt chuẩn quốc tế.</p>
                                </div>
                                <div class="bg-white rounded-xl p-4 border border-lk-border">
                                    <div class="font-bold text-lk-green mb-1">Sứ mệnh</div>
                                    <p class="text-lk-muted leading-relaxed">Chuẩn hóa quy trình canh tác bền vững, tối ưu hiệu quả đầu tư cho đối tác bằng mô hình lấy ngắn nuôi dài, đồng thời phục hồi hệ sinh thái rừng và gia tăng giá trị tín chỉ carbon.</p>
                                </div>
                                <div class="bg-white rounded-xl p-4 border border-lk-border">
                                    <div class="font-bold text-lk-gold mb-1">Giá trị cốt lõi</div>
                                    <p class="text-lk-muted leading-relaxed"><strong>Khoa học – Minh bạch – Bền vững – Đồng hành dài lâu</strong> trong từng dự án nông lâm và từng sản phẩm trầm hương Việt.</p>
                                </div>
                            </div>
                        </div>

                        <!-- Tab 3: Ban lãnh đạo & Đội ngũ chuyên gia -->
                        <div id="about-panel-team" class="about-panel hidden space-y-4">
                            <h3 class="text-lg sm:text-xl font-bold text-lk-green">Ban lãnh đạo & Đội ngũ chuyên gia nông học</h3>
                            <p class="text-sm sm:text-[15px] text-lk-muted leading-relaxed">
                                Hội tụ đội ngũ ban điều hành giàu kinh nghiệm quản trị đầu tư cùng các tiến sĩ, kỹ sư nông học, lâm sinh và chuyên gia công nghệ tạo trầm sinh học trực tiếp bám sát từng vùng trồng.
                            </p>
                            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                                <div class="bg-white rounded-xl p-4 border border-lk-border">
                                    <div class="font-bold text-lk-dark text-sm">Ban Điều Hành LK Group</div>
                                    <p class="text-xs text-lk-gold font-medium mt-0.5">Chiến lược & Đầu tư Farm</p>
                                    <p class="text-xs text-lk-muted mt-2 leading-relaxed">Hoạch định mô hình hợp tác đầu tư, kiểm soát dòng tiền và mở rộng thị trường xuất khẩu.</p>
                                </div>
                                <div class="bg-white rounded-xl p-4 border border-lk-border">
                                    <div class="font-bold text-lk-dark text-sm">Hội Đồng Cố Vấn Nông Học</div>
                                    <p class="text-xs text-lk-gold font-medium mt-0.5">Thổ nhưỡng & Canh tác</p>
                                    <p class="text-xs text-lk-muted mt-2 leading-relaxed">Chuyên gia quy hoạch đất, cải tạo sinh học, phòng trừ sâu bệnh tổng hợp IPM.</p>
                                </div>
                                <div class="bg-white rounded-xl p-4 border border-lk-border">
                                    <div class="font-bold text-lk-dark text-sm">Trung Tâm Nghiên Cứu Trầm</div>
                                    <p class="text-xs text-lk-gold font-medium mt-0.5">Giống Dó Bầu & Cấy Trầm</p>
                                    <p class="text-xs text-lk-muted mt-2 leading-relaxed">Nghiên cứu nguồn gen Dó Bầu chất lượng cao và ứng dụng vi sinh tạo trầm tự nhiên.</p>
                                </div>
                            </div>
                        </div>

                        <!-- Tab 4: Năng lực & Chứng nhận -->
                        <div id="about-panel-certs" class="about-panel hidden space-y-4">
                            <h3 class="text-lg sm:text-xl font-bold text-lk-green">Năng lực & Chứng nhận canh tác bền vững</h3>
                            <p class="text-sm sm:text-[15px] text-lk-muted leading-relaxed">
                                LK Group chuẩn hóa toàn bộ quy trình vận hành farm, vùng nguyên liệu và nhà xưởng chế biến đáp ứng các tiêu chuẩn khắt khe trong nước và quốc tế:
                            </p>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm">
                                <div class="bg-white rounded-xl p-4 border border-lk-border flex items-start gap-3">
                                    <div class="w-9 h-9 rounded-lg bg-lk-green text-white font-bold text-xs flex items-center justify-center shrink-0">VG</div>
                                    <div>
                                        <div class="font-bold text-lk-dark">Tiêu chuẩn VietGAP</div>
                                        <p class="text-xs text-lk-muted mt-1">Thực hành sản xuất nông nghiệp tốt, minh bạch nhật ký canh tác và an toàn sinh học.</p>
                                    </div>
                                </div>
                                <div class="bg-white rounded-xl p-4 border border-lk-border flex items-start gap-3">
                                    <div class="w-9 h-9 rounded-lg bg-lk-greenLight text-white font-bold text-xs flex items-center justify-center shrink-0">GG</div>
                                    <div>
                                        <div class="font-bold text-lk-dark">Định hướng GlobalGAP</div>
                                        <p class="text-xs text-lk-muted mt-1">Chuẩn hóa truy xuất nguồn gốc nông sản, đáp ứng điều kiện xuất khẩu chính ngạch.</p>
                                    </div>
                                </div>
                                <div class="bg-white rounded-xl p-4 border border-lk-border flex items-start gap-3">
                                    <div class="w-9 h-9 rounded-lg bg-lk-gold text-white font-bold text-xs flex items-center justify-center shrink-0">FSC</div>
                                    <div>
                                        <div class="font-bold text-lk-dark">Chứng chỉ rừng bền vững FSC</div>
                                        <p class="text-xs text-lk-muted mt-1">Quản lý rừng trồng kinh tế, cây gỗ quý và rừng Dó Bầu theo chuẩn bảo tồn hệ sinh thái.</p>
                                    </div>
                                </div>
                                <div class="bg-white rounded-xl p-4 border border-lk-border flex items-start gap-3">
                                    <div class="w-9 h-9 rounded-lg bg-lk-dark text-white font-bold text-xs flex items-center justify-center shrink-0">CO2</div>
                                    <div>
                                        <div class="font-bold text-lk-dark">Tối ưu Tín chỉ Carbon</div>
                                        <p class="text-xs text-lk-muted mt-1">Đo đạc sinh khối rừng nông lâm kết hợp, gia tăng nguồn thu xanh dài hạn cho farm.</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Cột phải: Thư viện 3 hình ảnh thực tế của công ty LK Group -->
                    <div class="lg:col-span-5 space-y-3">
                        <div class="rounded-2xl overflow-hidden border border-lk-border shadow-sm aspect-[16/10] bg-lk-greenSoft">
                            <img
                                id="company-main-img"
                                src="https://drive.google.com/thumbnail?id=192rWSvPTv5k1ROkd13KuMQZVqg58KAXL&sz=w1000"
                                data-fallback="https://lh3.googleusercontent.com/d/192rWSvPTv5k1ROkd13KuMQZVqg58KAXL"
                                alt="Hoạt động thực tế LK Group"
                                class="w-full h-full object-cover transition-all duration-300"
                                onerror="handleImgError(this, 'LK+GROUP+HOAT+DONG')"
                            >
                        </div>
                        <div class="grid grid-cols-3 gap-2.5">
                            <button type="button" onclick="setCompanyPhoto('192rWSvPTv5k1ROkd13KuMQZVqg58KAXL')" class="rounded-xl overflow-hidden border-2 border-lk-green aspect-[16/10] focus:outline-none">
                                <img src="https://drive.google.com/thumbnail?id=192rWSvPTv5k1ROkd13KuMQZVqg58KAXL&sz=w500" data-fallback="https://lh3.googleusercontent.com/d/192rWSvPTv5k1ROkd13KuMQZVqg58KAXL" alt="Ảnh công ty LK Group 1" class="w-full h-full object-cover" onerror="handleImgError(this, 'LK+1')">
                            </button>
                            <button type="button" onclick="setCompanyPhoto('1PZIS1thylloRZXuw_vI3wgoicuttKtHo')" class="rounded-xl overflow-hidden border border-lk-border hover:border-lk-green aspect-[16/10] focus:outline-none">
                                <img src="https://drive.google.com/thumbnail?id=1PZIS1thylloRZXuw_vI3wgoicuttKtHo&sz=w500" data-fallback="https://lh3.googleusercontent.com/d/1PZIS1thylloRZXuw_vI3wgoicuttKtHo" alt="Ảnh công ty LK Group 2" class="w-full h-full object-cover" onerror="handleImgError(this, 'LK+2')">
                            </button>
                            <button type="button" onclick="setCompanyPhoto('18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM')" class="rounded-xl overflow-hidden border border-lk-border hover:border-lk-green aspect-[16/10] focus:outline-none">
                                <img src="https://drive.google.com/thumbnail?id=18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM&sz=w500" data-fallback="https://lh3.googleusercontent.com/d/18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM" alt="Ảnh công ty LK Group 3" class="w-full h-full object-cover" onerror="handleImgError(this, 'LK+3')">
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- MỤC 3: LĨNH VỰC HOẠT ĐỘNG (4 CỘT FLATSOME CHUẨN VỚI 4 ẢNH DRIVE)      -->
        <!-- ===================================================================== -->
        <section id="linh-vuc" class="py-12 lg:py-16 bg-lk-greenSoft">
            <div class="lk-container">
                <div class="text-center mb-8 lg:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Lĩnh Vực Hoạt Động
                    </h2>
                    <p class="mt-3 text-sm sm:text-base text-lk-muted max-w-3xl mx-auto">
                        Giải pháp toàn diện từ tư vấn kỹ thuật nông học, thiết kế cơ cấu cây trồng ngắn – dài ngày đến đầu tư vận hành trang trại bền vững.
                    </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                    <!-- 1. Tư vấn nông học chuyên sâu -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[16/11] w-full overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1iC83extHc_IR24Do2eDgPNQv2z32qYo2&sz=w900"
                                data-fallback="https://lh3.googleusercontent.com/d/1iC83extHc_IR24Do2eDgPNQv2z32qYo2"
                                alt="Tư vấn nông học chuyên sâu"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'TU+VAN+NONG+HOC')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-lk-green leading-snug mb-2">
                                Tư vấn nông học chuyên sâu
                            </h3>
                            <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                                Khảo sát thổ nhưỡng, quy hoạch vùng trồng tối ưu, phác đồ cải tạo đất sinh học, quy trình kỹ thuật canh tác và phòng trừ sâu bệnh tổng hợp hiệu quả.
                            </p>
                            <a href="#lien-he" class="mt-4 inline-flex items-center text-xs sm:text-sm font-semibold text-lk-gold hover:text-lk-green transition-colors">
                                Đăng ký tư vấn →
                            </a>
                        </div>
                    </article>

                    <!-- 2. Phát triển cây trồng ngắn ngày -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[16/11] w-full overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=13BhYGHvShcyP80t-0GPwBNu6Q2oQk9MJ&sz=w900"
                                data-fallback="https://lh3.googleusercontent.com/d/13BhYGHvShcyP80t-0GPwBNu6Q2oQk9MJ"
                                alt="Phát triển cây trồng ngắn ngày"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'CAY+TRONG+NGAN+NGAY')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-lk-green leading-snug mb-2">
                                Phát triển cây trồng ngắn ngày
                            </h3>
                            <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                                Xây dựng các mô hình cây công nghiệp ngắn ngày, cây dược liệu bản địa, hoa màu năng suất cao giúp tạo dòng tiền sớm và thu hồi vốn nhanh theo chiến lược lấy ngắn nuôi dài.
                            </p>
                            <a href="#lien-he" class="mt-4 inline-flex items-center text-xs sm:text-sm font-semibold text-lk-gold hover:text-lk-green transition-colors">
                                Xem mô hình canh tác →
                            </a>
                        </div>
                    </article>

                    <!-- 3. Phát triển cây trồng dài ngày & Lâm nghiệp -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[16/11] w-full overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1RguUlqcSVj_HWwj-21GAShXU7FH8TL2D&sz=w900"
                                data-fallback="https://lh3.googleusercontent.com/d/1RguUlqcSVj_HWwj-21GAShXU7FH8TL2D"
                                alt="Phát triển cây trồng dài ngày & Lâm nghiệp"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'CAY+DAI+NGAY+LAM+NGHIEP')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-lk-green leading-snug mb-2">
                                Phát triển cây trồng dài ngày & Lâm nghiệp
                            </h3>
                            <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                                Quy hoạch rừng trồng kinh tế bền vững, vườn cây ăn quả lâu năm giá trị thương phẩm cao, trồng rừng gỗ quý và vùng nguyên liệu Dó Bầu tạo tài sản tích lũy dài hạn.
                            </p>
                            <a href="#lien-he" class="mt-4 inline-flex items-center text-xs sm:text-sm font-semibold text-lk-gold hover:text-lk-green transition-colors">
                                Tìm hiểu giải pháp →
                            </a>
                        </div>
                    </article>

                    <!-- 4. Đầu tư & Quản lý Farm nông lâm nghiệp bền vững -->
                    <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[16/11] w-full overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1gLlWXquaGmyu3SA6hfQaQT7XC1uBtnCH&sz=w900"
                                data-fallback="https://lh3.googleusercontent.com/d/1gLlWXquaGmyu3SA6hfQaQT7XC1uBtnCH"
                                alt="Đầu tư & Quản lý Farm nông lâm nghiệp bền vững"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'FARM+NONG+LAM+BEN+VUNG')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex-1 flex flex-col">
                            <h3 class="text-base font-bold text-lk-green leading-snug mb-2">
                                Đầu tư & Quản lý Farm nông lâm nghiệp bền vững
                            </h3>
                            <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                                Triển khai mô hình nông lâm kết hợp (Agroforestry) đa tầng tán, vận hành chuyên nghiệp, tối ưu hóa hệ sinh thái tự nhiên và khai thác tiềm năng tín chỉ carbon xanh.
                            </p>
                            <a href="#du-an-dau-tu" class="mt-4 inline-flex items-center text-xs sm:text-sm font-semibold text-lk-gold hover:text-lk-green transition-colors">
                                Xem cơ hội đầu tư →
                            </a>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- MỤC 4: CHUỖI GIÁ TRỊ TRẦM HƯƠNG VIỆT NAM (5 GIAI ĐOẠN KHÉP KÍN)        -->
        <!-- ===================================================================== -->
        <section id="tram-huong" class="py-12 lg:py-16 bg-white">
            <div class="lk-container">
                <div class="text-center mb-8 lg:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Chuỗi Giá Trị Trầm Hương Việt Nam
                    </h2>
                    <p class="mt-3 text-sm sm:text-base text-lk-muted max-w-3xl mx-auto">
                        LK Group làm chủ trọn vẹn 5 mắt xích cốt lõi, nâng tầm giá trị trầm hương Việt từ vùng trồng Dó Bầu chuẩn sạch đến sản phẩm xuất khẩu cao cấp.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 items-stretch">
                    <!-- Ảnh đại diện chuỗi giá trị trầm hương -->
                    <div class="lg:col-span-5 flex flex-col">
                        <div class="rounded-2xl overflow-hidden border border-lk-border shadow-sm flex-1 min-h-[260px] bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19&sz=w1200"
                                data-fallback="https://lh3.googleusercontent.com/d/1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19"
                                alt="Chuỗi giá trị Trầm hương Việt Nam LK Group"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'TRAM+HUONG+VIET+NAM')"
                            >
                        </div>
                    </div>

                    <!-- 5 Giai đoạn chuỗi giá trị Trầm hương -->
                    <div class="lg:col-span-7 flex flex-col justify-between gap-3">
                        <div class="p-4 rounded-xl bg-lk-greenSoft/70 border border-lk-border flex items-start gap-3.5">
                            <div class="w-8 h-8 rounded-lg bg-lk-green text-white font-bold text-sm flex items-center justify-center shrink-0">01</div>
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-lk-green">Quy hoạch & Phát triển vùng nguyên liệu Dó Bầu</h3>
                                <p class="text-xs sm:text-sm text-lk-muted mt-1 leading-relaxed">Tuyển chọn nguồn giống Dó Bầu chất lượng cao, quy hoạch mật độ trồng xen canh khoa học tại các vùng thổ nhưỡng trọng điểm miền Trung và Tây Nguyên.</p>
                            </div>
                        </div>

                        <div class="p-4 rounded-xl bg-lk-greenSoft/70 border border-lk-border flex items-start gap-3.5">
                            <div class="w-8 h-8 rounded-lg bg-lk-gold text-white font-bold text-sm flex items-center justify-center shrink-0">02</div>
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-lk-green">Công nghệ tạo trầm sinh học</h3>
                                <p class="text-xs sm:text-sm text-lk-muted mt-1 leading-relaxed">Ứng dụng chế phẩm vi sinh an toàn không hóa chất độc hại, kích thích cây Dó Bầu tiết nhựa trầm tự nhiên, cho tỷ lệ tụ dầu cao và hương thơm thanh khiết.</p>
                            </div>
                        </div>

                        <div class="p-4 rounded-xl bg-lk-greenSoft/70 border border-lk-border flex items-start gap-3.5">
                            <div class="w-8 h-8 rounded-lg bg-lk-green text-white font-bold text-sm flex items-center justify-center shrink-0">03</div>
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-lk-green">Thu hoạch & Chế biến sâu</h3>
                                <p class="text-xs sm:text-sm text-lk-muted mt-1 leading-relaxed">Khai thác đúng chu kỳ tuổi trầm, chế tác trầm cảnh, trầm miếng, chưng cất tinh dầu trầm nguyên chất, sản xuất nhang trầm và sản phẩm chăm sóc sức khỏe.</p>
                            </div>
                        </div>

                        <div class="p-4 rounded-xl bg-lk-greenSoft/70 border border-lk-border flex items-start gap-3.5">
                            <div class="w-8 h-8 rounded-lg bg-lk-gold text-white font-bold text-sm flex items-center justify-center shrink-0">04</div>
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-lk-green">Thương mại hóa & Xuất khẩu</h3>
                                <p class="text-xs sm:text-sm text-lk-muted mt-1 leading-relaxed">Xây dựng thương hiệu trầm hương Việt chuẩn truy xuất nguồn gốc, kết nối phân phối trong nước và xuất khẩu sang thị trường Trung Đông, Nhật Bản, Đài Loan, Châu Âu.</p>
                            </div>
                        </div>

                        <div class="p-4 rounded-xl bg-lk-greenSoft/70 border border-lk-border flex items-start gap-3.5">
                            <div class="w-8 h-8 rounded-lg bg-lk-green text-white font-bold text-sm flex items-center justify-center shrink-0">05</div>
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-lk-green">Hợp tác đầu tư & Bao tiêu sản phẩm</h3>
                                <p class="text-xs sm:text-sm text-lk-muted mt-1 leading-relaxed">Liên kết đầu tư trồng rừng Dó Bầu cùng đối tác, chuyển giao kỹ thuật trọn gói và ký hợp đồng cam kết bao tiêu toàn bộ sản phẩm trầm sau thu hoạch.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- MỤC 5: HỆ THỐNG FARM & CHI NHÁNH (5 CHI NHÁNH VỚI 5 ẢNH DRIVE)        -->
        <!-- ===================================================================== -->
        <section id="he-thong-farm" class="py-12 lg:py-16 bg-lk-greenSoft">
            <div class="lk-container">
                <div class="text-center mb-8 lg:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Hệ Thống Farm & Chi Nhánh
                    </h2>
                    <p class="mt-3 text-sm sm:text-base text-lk-muted max-w-3xl mx-auto">
                        Mạng lưới chi nhánh và vùng nguyên liệu chiến lược của LK Group trải dài khắp miền Trung và Tây Nguyên.
                    </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4 lg:gap-5">
                    <!-- 1. LK Đắk Lắk -->
                    <div class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1BiCYeKK2XCxWcFRtfmKCwL67TMOkWEvq&sz=w800"
                                data-fallback="https://lh3.googleusercontent.com/d/1BiCYeKK2XCxWcFRtfmKCwL67TMOkWEvq"
                                alt="LK Đắk Lắk"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+DAK+LAK')"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Đắk Lắk</h3>
                            <p class="text-xs sm:text-[13px] text-lk-muted leading-relaxed">
                                Trọng điểm cây công nghiệp dài ngày, cây ăn quả và nông lâm kết hợp Tây Nguyên.
                            </p>
                        </div>
                    </div>

                    <!-- 2. LK Khánh Hòa -->
                    <div class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1t1xBbZKO6oBPTshGh1sIAfVUEP6eOSdT&sz=w800"
                                data-fallback="https://lh3.googleusercontent.com/d/1t1xBbZKO6oBPTshGh1sIAfVUEP6eOSdT"
                                alt="LK Khánh Hòa"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+KHANH+HOA')"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Khánh Hòa</h3>
                            <p class="text-xs sm:text-[13px] text-lk-muted leading-relaxed">
                                Thủ phủ trầm hương, nghiên cứu giống Dó Bầu và chế biến sâu tinh hoa trầm Việt.
                            </p>
                        </div>
                    </div>

                    <!-- 3. LK Đà Nẵng -->
                    <div class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=119BaZz8bifYzDw_A4g-FRmTA8DrHvbHP&sz=w800"
                                data-fallback="https://lh3.googleusercontent.com/d/119BaZz8bifYzDw_A4g-FRmTA8DrHvbHP"
                                alt="LK Đà Nẵng"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+DA+NANG')"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Đà Nẵng</h3>
                            <p class="text-xs sm:text-[13px] text-lk-muted leading-relaxed">
                                Trung tâm điều phối miền Trung, xúc tiến thương mại và kết nối đầu tư.
                            </p>
                        </div>
                    </div>

                    <!-- 4. LK Quảng Trị -->
                    <div class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1n03aWrUqUfqwjKOsub9uUeTzgUIpnh4b&sz=w800"
                                data-fallback="https://lh3.googleusercontent.com/d/1n03aWrUqUfqwjKOsub9uUeTzgUIpnh4b"
                                alt="LK Quảng Trị"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+QUANG+TRI')"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Quảng Trị</h3>
                            <p class="text-xs sm:text-[13px] text-lk-muted leading-relaxed">
                                Vùng nguyên liệu rừng bền vững, cây dược liệu và vùng trồng Dó Bầu quy mô lớn.
                            </p>
                        </div>
                    </div>

                    <!-- 5. LK Hà Tĩnh -->
                    <div class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col sm:col-span-2 lg:col-span-1">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-lk-greenSoft">
                            <img
                                src="https://drive.google.com/thumbnail?id=1zk13sCqSjmmb1Tb6qcbtz5RnENkdCb-W&sz=w800"
                                data-fallback="https://lh3.googleusercontent.com/d/1zk13sCqSjmmb1Tb6qcbtz5RnENkdCb-W"
                                alt="LK Hà Tĩnh"
                                class="w-full h-full object-cover"
                                onerror="handleImgError(this, 'LK+HA+TINH')"
                            >
                        </div>
                        <div class="p-4 flex-1 flex flex-col">
                            <h3 class="text-sm sm:text-base font-bold text-lk-green mb-1.5">LK Hà Tĩnh</h3>
                            <p class="text-xs sm:text-[13px] text-lk-muted leading-relaxed">
                                Vùng phát triển trang trại tổng hợp, cây ăn quả và trầm hương Bắc Trung Bộ.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- SẢN PHẨM, GIỐNG CÂY & GÓI DỊCH VỤ: 2 CỘT MOBILE, GIÁ & GIẢM GIÁ %     -->
        <!-- Góc trên bên trái có giảm giá %, tên sản phẩm đầy đủ không thiếu chữ  -->
        <!-- ===================================================================== -->
        <section id="san-pham" class="py-12 lg:py-16 bg-white">
            <div class="lk-container">
                <div class="text-center mb-8 lg:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Sản Phẩm, Giống Cây & Gói Tư Vấn
                    </h2>
                    <p class="mt-3 text-sm sm:text-base text-lk-muted max-w-3xl mx-auto">
                        Cung cấp cây giống chất lượng cao, giải pháp nông học, sản phẩm trầm hương chế biến sâu và các gói hợp tác đầu tư ưu đãi.
                    </p>
                </div>

                <!-- Lưới sản phẩm: 2 cột trên điện thoại, 4 cột trên máy tính -->
                <div id="product-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4 lg:gap-5">
                    <!-- Sản phẩm được render tự động qua JavaScript để dễ quản lý & xem chi tiết -->
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- MỤC 6: DỰ ÁN & CƠ HỘI ĐẦU TƯ (3 KHỐI FLATSOME RÕ RÀNG, MINH BẠCH)     -->
        <!-- ===================================================================== -->
        <section id="du-an-dau-tu" class="py-12 lg:py-16 bg-lk-greenSoft">
            <div class="lk-container">
                <div class="text-center mb-8 lg:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Dự Án & Cơ Hội Đầu Tư
                    </h2>
                    <p class="mt-3 text-sm sm:text-base text-lk-muted max-w-3xl mx-auto">
                        Minh bạch tiến độ thực tế tại các farm, đa dạng gói hợp tác đầu tư nông lâm nghiệp và cam kết bao tiêu đầu ra rõ ràng.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-5 lg:gap-6">
                    <!-- 6.1 Danh mục dự án đang triển khai -->
                    <div class="bg-white rounded-2xl border border-lk-border p-5 sm:p-6 flex flex-col">
                        <div class="w-10 h-10 rounded-xl bg-lk-green text-white font-bold text-sm flex items-center justify-center mb-4">01</div>
                        <h3 class="text-lg font-bold text-lk-green mb-3">Danh mục dự án đang triển khai</h3>
                        <p class="text-xs sm:text-sm text-lk-muted leading-relaxed mb-4">
                            Cập nhật tiến độ quy hoạch, diện tích trồng mới và báo cáo sinh trưởng định kỳ trực tiếp tại hệ thống farm LK Group.
                        </p>
                        <ul class="space-y-3 text-xs sm:text-sm text-lk-dark flex-1">
                            <li class="p-3 rounded-xl bg-lk-greenSoft border border-lk-border">
                                <div class="font-semibold text-lk-green">Farm Dó Bầu & Dược liệu Quảng Trị</div>
                                <div class="text-xs text-lk-muted mt-1">Quy mô: 180 ha • Tiến độ: Đã xuống giống 85%</div>
                            </li>
                            <li class="p-3 rounded-xl bg-lk-greenSoft border border-lk-border">
                                <div class="font-semibold text-lk-green">Farm Nông Lâm Kết Hợp Đắk Lắk</div>
                                <div class="text-xs text-lk-muted mt-1">Quy mô: 250 ha • Tiến độ: Đang thu hoạch cây ngắn ngày</div>
                            </li>
                            <li class="p-3 rounded-xl bg-lk-greenSoft border border-lk-border">
                                <div class="font-semibold text-lk-green">Vùng Trầm Hương Sinh Học Khánh Hòa</div>
                                <div class="text-xs text-lk-muted mt-1">Quy mô: 120 ha • Tiến độ: Giai đoạn cấy trầm năm thứ 6</div>
                            </li>
                        </ul>
                        <a href="#lien-he" class="mt-5 inline-flex items-center justify-center w-full py-2.5 px-4 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white font-semibold text-xs sm:text-sm transition-colors">
                            Nhận hồ sơ tiến độ dự án
                        </a>
                    </div>

                    <!-- 6.2 Mô hình hợp tác đầu tư Farm -->
                    <div class="bg-white rounded-2xl border border-lk-border p-5 sm:p-6 flex flex-col">
                        <div class="w-10 h-10 rounded-xl bg-lk-gold text-white font-bold text-sm flex items-center justify-center mb-4">02</div>
                        <h3 class="text-lg font-bold text-lk-green mb-3">Mô hình hợp tác đầu tư Farm</h3>
                        <p class="text-xs sm:text-sm text-lk-muted leading-relaxed mb-4">
                            Thiết kế linh hoạt theo nguồn vốn và quỹ đất của nhà đầu tư cá nhân hoặc doanh nghiệp mong muốn sở hữu tài sản xanh bền vững.
                        </p>
                        <ul class="space-y-3 text-xs sm:text-sm text-lk-dark flex-1">
                            <li class="p-3 rounded-xl bg-lk-greenSoft border border-lk-border">
                                <div class="font-semibold text-lk-green">Gói Đầu Tư Vườn Dó Bầu Tạo Trầm</div>
                                <div class="text-xs text-lk-muted mt-1">Sở hữu trực tiếp lô cây Dó Bầu gắn mã định danh, chăm sóc & cấy trầm trọn gói.</div>
                            </li>
                            <li class="p-3 rounded-xl bg-lk-greenSoft border border-lk-border">
                                <div class="font-semibold text-lk-green">Gói Hợp Tác Nông Lâm Lấy Ngắn Nuôi Dài</div>
                                <div class="text-xs text-lk-muted mt-1">Kết hợp cây ngắn ngày tạo doanh thu hằng năm và cây lâm nghiệp sinh lợi lớn dài hạn.</div>
                            </li>
                            <li class="p-3 rounded-xl bg-lk-greenSoft border border-lk-border">
                                <div class="font-semibold text-lk-green">Gói Tư Vấn & Vận Hành Farm Chìa Khóa Trao Tay</div>
                                <div class="text-xs text-lk-muted mt-1">LK Group quy hoạch, cung cấp giống, bố trí kỹ sư vận hành trên chính quỹ đất của đối tác.</div>
                            </li>
                        </ul>
                        <a href="#lien-he" class="mt-5 inline-flex items-center justify-center w-full py-2.5 px-4 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white font-semibold text-xs sm:text-sm transition-colors">
                            Đăng ký nhận bảng dự toán
                        </a>
                    </div>

                    <!-- 6.3 Chính sách & Cam kết -->
                    <div class="bg-white rounded-2xl border border-lk-border p-5 sm:p-6 flex flex-col">
                        <div class="w-10 h-10 rounded-xl bg-lk-green text-white font-bold text-sm flex items-center justify-center mb-4">03</div>
                        <h3 class="text-lg font-bold text-lk-green mb-3">Chính sách & Cam kết</h3>
                        <p class="text-xs sm:text-sm text-lk-muted leading-relaxed mb-4">
                            Đặt quyền lợi và sự an toàn vốn của nhà đầu tư lên hàng đầu thông qua khung pháp lý rõ ràng và kiểm soát kỹ thuật nghiêm ngặt.
                        </p>
                        <ul class="space-y-3 text-xs sm:text-sm text-lk-dark flex-1">
                            <li class="p-3 rounded-xl bg-lk-greenSoft border border-lk-border">
                                <div class="font-semibold text-lk-green">Phân chia lợi nhuận minh bạch</div>
                                <div class="text-xs text-lk-muted mt-1">Hợp đồng công chứng/pháp lý rõ ràng, cập nhật báo cáo tài chính và sản lượng định kỳ theo quý.</div>
                            </li>
                            <li class="p-3 rounded-xl bg-lk-greenSoft border border-lk-border">
                                <div class="font-semibold text-lk-green">Quản trị rủi ro nông học chủ động</div>
                                <div class="text-xs text-lk-muted mt-1">Hệ thống tưới tiêu chuẩn hóa, dự phòng cây giống thay thế và giám sát dịch hại liên tục bởi kỹ sư.</div>
                            </li>
                            <li class="p-3 rounded-xl bg-lk-greenSoft border border-lk-border">
                                <div class="font-semibold text-lk-green">Cam kết bao tiêu đầu ra 100%</div>
                                <div class="text-xs text-lk-muted mt-1">LK Group thu mua toàn bộ nông sản, gỗ trầm và tinh dầu đạt chuẩn theo giá thị trường thỏa thuận.</div>
                            </li>
                        </ul>
                        <a href="#lien-he" class="mt-5 inline-flex items-center justify-center w-full py-2.5 px-4 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white font-semibold text-xs sm:text-sm transition-colors">
                            Trao đổi chính sách hợp tác
                        </a>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- MỤC 7: TIN TỨC & KIẾN THỨC NÔNG LÂM (CÓ DANH MỤC BÀI VIẾT TRANG CHỦ)   -->
        <!-- ===================================================================== -->
        <section id="tin-tuc" class="py-12 lg:py-16 bg-white">
            <div class="lk-container">
                <div class="text-center mb-6 lg:mb-8">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Tin Tức & Kiến Thức Nông Lâm
                    </h2>
                    <p class="mt-3 text-sm sm:text-base text-lk-muted max-w-3xl mx-auto">
                        Cập nhật hoạt động LK Group, chia sẻ kỹ thuật canh tác nông học và chuyên đề văn hóa – thị trường trầm hương Việt Nam.
                    </p>
                </div>

                <!-- Danh mục bài viết ngay trên trang chủ -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-8">
                    <button type="button" onclick="filterPosts('all')" data-cat="all" class="post-cat-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-green text-white transition-colors">
                        Tất cả bài viết
                    </button>
                    <button type="button" onclick="filterPosts('lk-news')" data-cat="lk-news" class="post-cat-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-greenSoft text-lk-dark hover:bg-lk-border transition-colors">
                        Tin tức LK Group
                    </button>
                    <button type="button" onclick="filterPosts('agronomy')" data-cat="agronomy" class="post-cat-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-greenSoft text-lk-dark hover:bg-lk-border transition-colors">
                        Cẩm nang nông học
                    </button>
                    <button type="button" onclick="filterPosts('agarwood')" data-cat="agarwood" class="post-cat-btn px-4 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-lk-greenSoft text-lk-dark hover:bg-lk-border transition-colors">
                        Văn hóa & Thị trường Trầm hương
                    </button>
                </div>

                <!-- Lưới bài viết kiểu Flatsome -->
                <div id="posts-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5 lg:gap-6">
                    <!-- Bài viết được render từ JavaScript -->
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- MỤC 8: FORM YÊU CẦU BÁO GIÁ, FANPAGE & BẢN ĐỒ GOOGLE MAP TRANG CHỦ     -->
        <!-- ===================================================================== -->
        <section id="lien-he" class="py-12 lg:py-16 bg-lk-greenSoft border-t border-lk-border">
            <div class="lk-container">
                <div class="text-center mb-8 lg:mb-10">
                    <h2 class="flatsome-heading text-xl sm:text-2xl lg:text-3xl font-extrabold text-lk-green uppercase tracking-tight">
                        Liên Hệ, Báo Giá & Bản Đồ Chỉ Đường
                    </h2>
                    <p class="mt-3 text-sm sm:text-base text-lk-muted max-w-3xl mx-auto">
                        Gửi yêu cầu tư vấn kỹ thuật nông học, báo giá cây giống, hợp tác đầu tư farm hoặc ghé thăm trực tiếp văn phòng LK GROUP tại Đà Nẵng.
                    </p>
                </div>

                <!-- Hàng 1: Form Yêu Cầu & Báo Giá (Trái) + Fanpage & Thông tin Liên hệ (Phải) -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-8 mb-8">
                    <!-- Form yêu cầu và báo giá ngay trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-2xl border border-lk-border p-5 sm:p-7 shadow-sm">
                        <h3 class="text-lg sm:text-xl font-bold text-lk-green mb-1">Gửi Yêu Cầu Tư Vấn & Báo Giá</h3>
                        <p class="text-xs sm:text-sm text-lk-muted mb-5">Đội ngũ chuyên gia nông học và tư vấn đầu tư LK Group sẽ liên hệ hỗ trợ trong thời gian sớm nhất.</p>

                        <form id="quote-form" class="space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-lk-dark mb-1.5">Họ và tên *</label>
                                    <input id="q-name" name="name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm focus:outline-none focus:border-lk-green">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs font-semibold text-lk-dark mb-1.5">Số điện thoại / Zalo *</label>
                                    <input id="q-phone" name="phone" type="tel" required placeholder="VD: 0984.113.366" class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm focus:outline-none focus:border-lk-green">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="q-email" class="block text-xs font-semibold text-lk-dark mb-1.5">Email (nếu có)</label>
                                    <input id="q-email" name="email" type="email" placeholder="example@gmail.com" class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm focus:outline-none focus:border-lk-green">
                                </div>
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-lk-dark mb-1.5">Nhu cầu tư vấn & báo giá *</label>
                                    <select id="q-service" name="service" class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm bg-white focus:outline-none focus:border-lk-green">
                                        <option value="Tư vấn nông học & quy hoạch vùng trồng">Tư vấn nông học & quy hoạch vùng trồng</option>
                                        <option value="Báo giá cây giống ngắn ngày / dài ngày / Dó Bầu">Báo giá cây giống ngắn ngày / dài ngày / Dó Bầu</option>
                                        <option value="Đầu tư & hợp tác quản lý Farm bền vững">Đầu tư & hợp tác quản lý Farm bền vững</option>
                                        <option value="Công nghệ tạo trầm sinh học & sản phẩm Trầm hương">Công nghệ tạo trầm sinh học & sản phẩm Trầm hương</option>
                                        <option value="Hợp tác bao tiêu đầu ra & xuất khẩu">Hợp tác bao tiêu đầu ra & xuất khẩu</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label for="q-area" class="block text-xs font-semibold text-lk-dark mb-1.5">Khu vực / Quy mô diện tích dự kiến</label>
                                <input id="q-area" name="area" type="text" placeholder="VD: 5 ha tại Quảng Trị / Đắk Lắk / Đà Nẵng..." class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm focus:outline-none focus:border-lk-green">
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-lk-dark mb-1.5">Nội dung yêu cầu chi tiết</label>
                                <textarea id="q-note" name="note" rows="3" placeholder="Mô tả nhu cầu báo giá, sản phẩm hoặc thời gian thuận tiện trao đổi..." class="w-full px-3.5 py-2.5 rounded-lg border border-lk-border text-sm focus:outline-none focus:border-lk-green"></textarea>
                            </div>

                            <div class="flex flex-wrap items-center gap-3 pt-1">
                                <button type="submit" class="px-6 py-3 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white font-semibold text-sm transition-colors shadow-sm">
                                    Gửi yêu cầu báo giá ngay
                                </button>
                                <span class="text-xs text-lk-muted">Hoặc gọi trực tiếp: <a href="tel:0984113366" class="font-bold text-lk-green hover:text-lk-gold">0984.113.366</a></span>
                            </div>

                            <!-- Khung thông báo gửi thành công (không dùng alert) -->
                            <div id="quote-feedback" class="hidden p-4 rounded-xl bg-lk-greenSoft border border-lk-green/30 text-sm text-lk-green font-medium"></div>
                        </form>
                    </div>

                    <!-- Cột phải: Fanpage chính thức ngoài trang chủ + Thông tin văn phòng -->
                    <div class="lg:col-span-5 flex flex-col gap-5">
                        <!-- Khung Fanpage LK GROUP hiển thị trực tiếp ngoài trang chủ -->
                        <div class="bg-white rounded-2xl border border-lk-border overflow-hidden shadow-sm">
                            <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
                                <div class="flex items-center gap-2 text-sm font-bold">
                                    <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
                                    <span>Fanpage Chính Thức LK GROUP</span>
                                </div>
                                <span class="text-[11px] opacity-90">Facebook</span>
                            </div>

                            <!-- Ảnh bìa & Avatar Fanpage -->
                            <div class="relative h-32 w-full bg-lk-green">
                                <img
                                    src="https://drive.google.com/thumbnail?id=18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM&sz=w800"
                                    data-fallback="https://lh3.googleusercontent.com/d/18YNbXpe_jp5gmmIDIm03sSegqPHjWXwM"
                                    alt="Ảnh bìa Fanpage LK GROUP"
                                    class="w-full h-full object-cover opacity-85"
                                    onerror="handleImgError(this, 'FANPAGE+LK+GROUP')"
                                >
                                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent"></div>
                                <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                                    <div class="w-12 h-12 rounded-xl bg-white p-1 border border-white shadow shrink-0 flex items-center justify-center">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w200"
                                            data-fallback="https://lh3.googleusercontent.com/d/1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp"
                                            alt="Avatar Fanpage LK GROUP"
                                            class="w-full h-full object-contain"
                                            onerror="handleImgError(this, 'LK')"
                                        >
                                    </div>
                                    <div class="text-white min-w-0">
                                        <div class="font-bold text-sm leading-tight">LK GROUP - Nông Lâm & Trầm Hương</div>
                                        <div class="text-[11px] text-white/85 mt-0.5">Cập nhật tiến độ farm & kỹ thuật mỗi ngày</div>
                                    </div>
                                </div>
                            </div>

                            <div class="p-4 flex flex-wrap items-center justify-between gap-2 bg-gray-50 border-t border-lk-border">
                                <a href="https://www.facebook.com/search/top?q=LK%20GROUP%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-[#1664cc] text-white text-xs font-semibold transition-colors">
                                    Theo dõi Fanpage
                                </a>
                                <a href="https://zalo.me/0984113366" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-white border border-lk-border hover:border-lk-green text-lk-dark text-xs font-semibold transition-colors">
                                    Nhắn tin tư vấn
                                </a>
                            </div>
                        </div>

                        <!-- Khung Thông Tin Liên Hệ Trực Tiếp -->
                        <div class="bg-white rounded-2xl border border-lk-border p-5 shadow-sm flex-1">
                            <h3 class="text-base font-bold text-lk-green mb-3">Thông Tin Trụ Sở Chính</h3>
                            <ul class="space-y-3 text-xs sm:text-sm text-lk-muted">
                                <li class="flex items-start gap-2.5">
                                    <svg class="w-4 h-4 text-lk-gold shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                                    <span><strong class="text-lk-dark">Địa chỉ:</strong> 668 Đường Trường Sơn, Phường Hải Vân, Tp. Đà Nẵng</span>
                                </li>
                                <li class="flex items-center gap-2.5">
                                    <svg class="w-4 h-4 text-lk-gold shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                                    <span><strong class="text-lk-dark">Hotline / Zalo:</strong> <a href="tel:0984113366" class="font-bold text-lk-green hover:text-lk-gold">0984.113.366</a></span>
                                </li>
                                <li class="flex items-center gap-2.5">
                                    <svg class="w-4 h-4 text-lk-gold shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9"/></svg>
                                    <span><strong class="text-lk-dark">Website:</strong> lkgroup.com</span>
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Hàng 2: Bản đồ Google Map hiển thị trực tiếp ngoài trang chủ -->
                <div class="bg-white rounded-2xl border border-lk-border overflow-hidden shadow-sm">
                    <div class="px-5 py-3.5 border-b border-lk-border flex flex-wrap items-center justify-between gap-3">
                        <div>
                            <h3 class="text-sm sm:text-base font-bold text-lk-green">Bản Đồ Google Map - Trụ Sở LK GROUP Đà Nẵng</h3>
                            <p class="text-xs text-lk-muted">668 Đường Trường Sơn, Phường Hải Vân, Tp. Đà Nẵng</p>
                        </div>
                        <a
                            href="https://maps.app.goo.gl/jNtB9KZxqHjbW5iG7"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="inline-flex items-center gap-1.5 px-4 py-2 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white text-xs font-semibold transition-colors"
                        >
                            Mở chỉ đường Google Maps →
                        </a>
                    </div>
                    <div class="w-full h-[280px] sm:h-[340px] lg:h-[380px] bg-lk-greenSoft">
                        <iframe
                            title="Bản đồ LK GROUP Đà Nẵng"
                            src="https://maps.google.com/maps?q=LK%20Group%20%C4%90%C3%A0%20N%E1%BA%B5ng%20Tr%C6%B0%E1%BB%9Dng%20S%C6%A1n&t=&z=15&ie=UTF8&iwloc=&output=embed"
                            width="100%"
                            height="100%"
                            style="border:0; display:block;"
                            allowfullscreen=""
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                        ></iframe>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ===================================================================== -->
    <!-- FOOTER: PHONG CÁCH FLATSOME ĐỒNG BỘ MÀU XANH LOGO LK GROUP            -->
    <!-- ===================================================================== -->
    <footer class="bg-lk-green text-white pt-12 pb-6 w-full">
        <div class="lk-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/15">
                <!-- Cột 1: Thương hiệu -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2.5 bg-white px-3 py-1.5 rounded-lg">
                        <img
                            src="https://drive.google.com/thumbnail?id=1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp&sz=w300"
                            data-fallback="https://lh3.googleusercontent.com/d/1R_8JSAA4xkq4qKt1gsRuKm_xD8HrUQwp"
                            alt="Logo LK GROUP"
                            class="h-8 w-auto object-contain"
                            onerror="handleImgError(this, 'LK')"
                        >
                        <span class="text-sm font-extrabold text-lk-green">LK GROUP</span>
                    </div>
                    <p class="text-xs sm:text-sm text-white/80 leading-relaxed">
                        Chuyên tư vấn nông học, trồng cây ngắn ngày & dài ngày, đầu tư farm nông lâm nghiệp bền vững và phát triển chuỗi giá trị trầm hương Việt Nam.
                    </p>
                </div>

                <!-- Cột 2: Danh mục -->
                <div>
                    <h4 class="text-sm font-bold uppercase tracking-wider text-lk-goldLight mb-3">Danh mục trang web</h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-white/80">
                        <li><a href="#trang-chu" class="hover:text-lk-goldLight transition-colors">Trang chủ</a></li>
                        <li><a href="#ve-lk-group" class="hover:text-lk-goldLight transition-colors">Về LK Group</a></li>
                        <li><a href="#linh-vuc" class="hover:text-lk-goldLight transition-colors">Lĩnh vực hoạt động</a></li>
                        <li><a href="#tram-huong" class="hover:text-lk-goldLight transition-colors">Chuỗi giá trị Trầm hương Việt Nam</a></li>
                        <li><a href="#du-an-dau-tu" class="hover:text-lk-goldLight transition-colors">Dự án & Cơ hội đầu tư</a></li>
                        <li><a href="#tin-tuc" class="hover:text-lk-goldLight transition-colors">Tin tức & Kiến thức nông lâm</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hệ thống chi nhánh -->
                <div>
                    <h4 class="text-sm font-bold uppercase tracking-wider text-lk-goldLight mb-3">Hệ thống Farm & Chi nhánh</h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-white/80">
                        <li><a href="#he-thong-farm" class="hover:text-lk-goldLight transition-colors">LK Đắk Lắk – Tây Nguyên</a></li>
                        <li><a href="#he-thong-farm" class="hover:text-lk-goldLight transition-colors">LK Khánh Hòa – Thủ phủ Trầm hương</a></li>
                        <li><a href="#he-thong-farm" class="hover:text-lk-goldLight transition-colors">LK Đà Nẵng – Trung tâm điều phối</a></li>
                        <li><a href="#he-thong-farm" class="hover:text-lk-goldLight transition-colors">LK Quảng Trị – Vùng nguyên liệu rừng</a></li>
                        <li><a href="#he-thong-farm" class="hover:text-lk-goldLight transition-colors">LK Hà Tĩnh – Trang trại tổng hợp</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Liên hệ -->
                <div>
                    <h4 class="text-sm font-bold uppercase tracking-wider text-lk-goldLight mb-3">Thông tin liên hệ</h4>
                    <ul class="space-y-2 text-xs sm:text-sm text-white/80 leading-relaxed">
                        <li><strong>Địa chỉ:</strong> 668 Đường Trường Sơn, Phường Hải Vân, Tp. Đà Nẵng</li>
                        <li><strong>Hotline:</strong> <a href="tel:0984113366" class="text-lk-goldLight font-bold hover:underline">0984.113.366</a></li>
                        <li><strong>Website:</strong> lkgroup.com</li>
                        <li>
                            <a href="https://maps.app.goo.gl/jNtB9KZxqHjbW5iG7" target="_blank" rel="noopener noreferrer" class="inline-block mt-1 text-lk-goldLight hover:underline">
                                Xem vị trí trên Google Maps →
                            </a>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-white/70 text-center sm:text-left">
                <p>© 2026 LK GROUP (lkgroup.com). Bảo lưu mọi quyền.</p>
                <p>Nông lâm nghiệp bền vững & Chuỗi giá trị Trầm hương Việt Nam</p>
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (DESKTOP & MOBILE)   -->
    <!-- ===================================================================== -->
    <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo nổi -->
        <a
            href="https://zalo.me/0984113366"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Chat Zalo LK GROUP"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition-all"
        >
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap pr-1">Zalo 0984.113.366</span>
        </a>

        <!-- Nút Facebook nổi -->
        <a
            href="https://www.facebook.com/search/top?q=LK%20GROUP%20%C4%90%C3%A0%20N%E1%BA%B5ng"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Fanpage Facebook LK GROUP"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition-all"
        >
            <svg class="w-6 h-6 fill-current shrink-0" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap pr-1">Facebook LK Group</span>
        </a>

        <!-- Nút Hotline nổi -->
        <a
            href="tel:0984113366"
            aria-label="Gọi Hotline 0984.113.366"
            class="hotline-pulse group flex items-center gap-2 bg-[#DC2626] hover:bg-[#B91C1C] text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition-all"
        >
            <svg class="w-6 h-6 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap pr-1">Hotline 0984.113.366</span>
        </a>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT (KHÔNG DÙNG ALERT)             -->
    <!-- ===================================================================== -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs">
        <div class="bg-white rounded-2xl max-w-xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-lk-border">
            <div class="sticky top-0 bg-white px-5 py-3.5 border-b border-lk-border flex items-center justify-between gap-3">
                <h3 id="modal-title" class="text-base sm:text-lg font-bold text-lk-green leading-snug">Chi tiết</h3>
                <button type="button" onclick="closeModal()" aria-label="Đóng" class="p-1.5 rounded-lg text-lk-muted hover:bg-lk-greenSoft">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <div id="modal-body" class="p-5 space-y-4 text-sm text-lk-muted"></div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- JAVASCRIPT: BANNER SLIDER, DỮ LIỆU SẢN PHẨM, BÀI VIẾT & TƯƠNG TÁC     -->
    <!-- ===================================================================== -->
    <script>
        /**
         * Xử lý dự phòng tải ảnh Google Drive:
         * Thử link lh3.googleusercontent.com trước, nếu vẫn lỗi thì dùng placeholder theo màu LK Group.
         */
        function handleImgError(img, label) {
            if (!img.dataset.triedFallback && img.dataset.fallback) {
                img.dataset.triedFallback = 'true';
                img.src = img.dataset.fallback;
                return;
            }
            img.onerror = null;
            img.src = 'https://placehold.co/800x520/14532D/FFFFFF?text=' + encodeURIComponent(label || 'LK GROUP');
        }

        /* -------------------------------------------------------------------
         * 1. MENU MOBILE DRAWER
         * ------------------------------------------------------------------- */
        const mobileBtn = document.getElementById('mobile-menu-btn');
        const closeMobileBtn = document.getElementById('close-mobile-menu');
        const mobileDrawer = document.getElementById('mobile-drawer');
        const mobileOverlay = document.getElementById('mobile-drawer-overlay');

        function openMobileMenu() {
            mobileDrawer.classList.remove('-translate-x-full');
            mobileOverlay.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeMobileMenu() {
            mobileDrawer.classList.add('-translate-x-full');
            mobileOverlay.classList.add('hidden');
            document.body.style.overflow = '';
        }

        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        if (mobileBtn) mobileBtn.addEventListener('click', openMobileMenu);
        if (closeMobileBtn) closeMobileBtn.addEventListener('click', closeMobileMenu);
        if (mobileOverlay) mobileOverlay.addEventListener('click', closeMobileMenu);

        /* -------------------------------------------------------------------
         * 2. BANNER SLIDER 2 ẢNH TỰ TRƯỢT CHUYÊN NGHIỆP + HỖ TRỢ VUỐT MOBILE
         * ------------------------------------------------------------------- */
        const slides = document.querySelectorAll('.banner-slide');
        const dots = document.querySelectorAll('.banner-dot');
        let currentSlide = 0;
        let slideTimer = null;

        function updateBannerUI() {
            slides.forEach((slide, idx) => {
                slide.classList.toggle('active', idx === currentSlide);
            });
            dots.forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.add('w-7', 'bg-lk-gold');
                    dot.classList.remove('w-2.5', 'bg-white/60');
                } else {
                    dot.classList.remove('w-7', 'bg-lk-gold');
                    dot.classList.add('w-2.5', 'bg-white/60');
                }
            });
        }

        function goToSlide(index) {
            currentSlide = (index + slides.length) % slides.length;
            updateBannerUI();
            restartAutoSlide();
        }

        function restartAutoSlide() {
            if (slideTimer) clearInterval(slideTimer);
            slideTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % slides.length;
                updateBannerUI();
            }, 5500);
        }

        document.getElementById('banner-prev').addEventListener('click', () => goToSlide(currentSlide - 1));
        document.getElementById('banner-next').addEventListener('click', () => goToSlide(currentSlide + 1));

        // Hỗ trợ vuốt cảm ứng trên điện thoại
        const heroSlider = document.getElementById('hero-slider');
        let touchStartX = 0;
        heroSlider.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        heroSlider.addEventListener('touchend', (e) => {
            const diff = e.changedTouches[0].screenX - touchStartX;
            if (Math.abs(diff) > 45) {
                goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
            }
        }, { passive: true });

        /* -------------------------------------------------------------------
         * 3. TAB VỀ LK GROUP & THƯ VIỆN ẢNH CÔNG TY
         * ------------------------------------------------------------------- */
        function switchAboutTab(tabKey) {
            document.querySelectorAll('.about-panel').forEach(p => p.classList.add('hidden'));
            const activePanel = document.getElementById('about-panel-' + tabKey);
            if (activePanel) activePanel.classList.remove('hidden');

            document.querySelectorAll('.about-tab-btn').forEach(btn => {
                btn.classList.remove('bg-lk-green', 'text-white');
                btn.classList.add('bg-lk-greenSoft', 'text-lk-dark');
            });
            const activeBtn = document.getElementById('tab-btn-' + tabKey);
            if (activeBtn) {
                activeBtn.classList.add('bg-lk-green', 'text-white');
                activeBtn.classList.remove('bg-lk-greenSoft', 'text-lk-dark');
            }
        }

        function setCompanyPhoto(fileId) {
            const mainImg = document.getElementById('company-main-img');
            if (!mainImg) return;
            mainImg.dataset.triedFallback = '';
            mainImg.dataset.fallback = 'https://lh3.googleusercontent.com/d/' + fileId;
            mainImg.src = 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w1000';
        }

        /* -------------------------------------------------------------------
         * 4. DANH SÁCH SẢN PHẨM (2 CỘT MOBILE, GIÁ & GIẢM GIÁ % GÓC TRÊN TRÁI)
         * ------------------------------------------------------------------- */
        const products = [
            {
                id: 1,
                name: 'Cây Giống Dó Bầu F1 Chuẩn Tạo Trầm (Bầu Lớn)',
                originalPrice: '65.000đ',
                salePrice: '52.000đ',
                discount: '-20%',
                imgId: '1t1xBbZKO6oBPTshGh1sIAfVUEP6eOSdT',
                desc: 'Giống Dó Bầu tuyển chọn tại vườn ươm LK Khánh Hòa, tỷ lệ sống cao, sinh trưởng khỏe, phù hợp trồng rừng nguyên liệu tạo trầm sinh học.'
            },
            {
                id: 2,
                name: 'Chế Phẩm Vi Sinh Tạo Trầm Sinh Học LK-Bio (1 Lít)',
                originalPrice: '1.850.000đ',
                salePrice: '1.570.000đ',
                discount: '-15%',
                imgId: '1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19',
                desc: 'Công nghệ vi sinh tạo trầm sạch không hóa chất độc hại, kích thích Dó Bầu tụ dầu tự nhiên đều thân và thơm ngọt sâu.'
            },
            {
                id: 3,
                name: 'Gói Tư Vấn Quy Hoạch & Cải Tạo Đất Nông Học (1 Ha)',
                originalPrice: '15.000.000đ',
                salePrice: '12.000.000đ',
                discount: '-20%',
                imgId: '1iC83extHc_IR24Do2eDgPNQv2z32qYo2',
                desc: 'Bao gồm phân tích mẫu đất, bản vẽ quy hoạch vùng trồng ngắn – dài ngày, hệ thống tưới và phác đồ cải tạo hữu cơ sinh học.'
            },
            {
                id: 4,
                name: 'Bộ Giống Cây Dược Liệu Ngắn Ngày Thu Hồi Vốn Nhanh',
                originalPrice: '4.200.000đ',
                salePrice: '3.650.000đ',
                discount: '-13%',
                imgId: '13BhYGHvShcyP80t-0GPwBNu6Q2oQk9MJ',
                desc: 'Gói giống cây dược liệu xen canh dưới tán rừng và vườn cây ăn quả, cho thu hoạch chỉ sau 6 – 9 tháng canh tác.'
            },
            {
                id: 5,
                name: 'Gói Giống Cây Ăn Quả & Gỗ Quý Lâm Nghiệp Bền Vững',
                originalPrice: '8.500.000đ',
                salePrice: '7.480.000đ',
                discount: '-12%',
                imgId: '1RguUlqcSVj_HWwj-21GAShXU7FH8TL2D',
                desc: 'Cung cấp giống chuẩn nguồn gốc kèm hướng dẫn kỹ thuật chăm sóc định kỳ từ đội ngũ kỹ sư nông học LK Group.'
            },
            {
                id: 6,
                name: 'Tinh Dầu Trầm Hương Nguyên Chất Khánh Hòa (5ml)',
                originalPrice: '4.500.000đ',
                salePrice: '3.825.000đ',
                discount: '-15%',
                imgId: '1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19',
                desc: 'Chưng cất hoàn toàn từ trầm hương vùng nguyên liệu sạch LK Khánh Hòa, hương ấm sâu bền lâu, đạt tiêu chuẩn xuất khẩu.'
            },
            {
                id: 7,
                name: 'Gói Thiết Kế Mô Hình Farm Nông Lâm Kết Hợp (Agroforestry)',
                originalPrice: '28.000.000đ',
                salePrice: '23.800.000đ',
                discount: '-15%',
                imgId: '1gLlWXquaGmyu3SA6hfQaQT7XC1uBtnCH',
                desc: 'Quy hoạch tổng thể trang trại đa tầng tán kết hợp tối ưu dòng tiền ngắn hạn và giá trị tín chỉ carbon dài hạn.'
            },
            {
                id: 8,
                name: 'Gói Hợp Tác Trồng & Chăm Sóc 100 Cây Dó Bầu Tạo Trầm',
                originalPrice: '60.000.000đ',
                salePrice: '54.000.000đ',
                discount: '-10%',
                imgId: '1n03aWrUqUfqwjKOsub9uUeTzgUIpnh4b',
                desc: 'Bao gồm cây giống, chăm sóc kỹ thuật, cấy tạo trầm sinh học và hợp đồng cam kết bao tiêu đầu ra từ LK Group.'
            }
        ];

        function renderProducts() {
            const container = document.getElementById('product-grid');
            if (!container) return;

            container.innerHTML = products.map(p => `
                <article class="flatsome-card bg-white rounded-xl sm:rounded-2xl border border-lk-border overflow-hidden flex flex-col min-w-0">
                    <div class="relative aspect-[4/3] w-full overflow-hidden bg-lk-greenSoft">
                        <!-- Giảm giá % ở góc trên bên trái sản phẩm kiểu Flatsome -->
                        <span class="absolute top-2 left-2 z-10 px-2 py-0.5 sm:px-2.5 sm:py-1 rounded-md bg-[#DC2626] text-white text-[11px] sm:text-xs font-bold shadow">
                            ${p.discount}
                        </span>
                        <img
                            src="https://drive.google.com/thumbnail?id=${p.imgId}&sz=w700"
                            data-fallback="https://lh3.googleusercontent.com/d/${p.imgId}"
                            alt="${p.name}"
                            class="w-full h-full object-cover"
                            onerror="handleImgError(this, 'SAN+PHAM+LK')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 flex-1 flex flex-col min-w-0">
                        <!-- Tên sản phẩm đầy đủ, tự xuống dòng gọn gàng không bị thiếu chữ hay tràn viền -->
                        <h3 class="text-[13px] sm:text-sm md:text-[15px] font-bold text-lk-dark leading-snug break-words mb-2">
                            ${p.name}
                        </h3>
                        <div class="mt-auto pt-1">
                            <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5 mb-3">
                                <span class="text-sm sm:text-base font-extrabold text-lk-green">${p.salePrice}</span>
                                <span class="text-[11px] sm:text-xs text-gray-400 line-through">${p.originalPrice}</span>
                            </div>
                            <button
                                type="button"
                                onclick="openProductModal(${p.id})"
                                class="w-full py-2 px-2.5 rounded-lg bg-lk-greenSoft hover:bg-lk-green text-lk-green hover:text-white border border-lk-green/20 text-xs font-semibold transition-colors"
                            >
                                Xem & Báo giá
                            </button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function openProductModal(id) {
            const p = products.find(item => item.id === id);
            if (!p) return;
            document.getElementById('modal-title').textContent = p.name;
            document.getElementById('modal-body').innerHTML = `
                <div class="relative rounded-xl overflow-hidden aspect-[16/10] bg-lk-greenSoft border border-lk-border">
                    <span class="absolute top-3 left-3 px-2.5 py-1 rounded-md bg-[#DC2626] text-white text-xs font-bold">${p.discount}</span>
                    <img src="https://drive.google.com/thumbnail?id=${p.imgId}&sz=w900" data-fallback="https://lh3.googleusercontent.com/d/${p.imgId}" alt="${p.name}" class="w-full h-full object-cover" onerror="handleImgError(this, 'LK+GROUP')">
                </div>
                <div class="flex items-baseline gap-3">
                    <span class="text-xl font-extrabold text-lk-green">${p.salePrice}</span>
                    <span class="text-sm text-gray-400 line-through">${p.originalPrice}</span>
                </div>
                <p class="leading-relaxed text-lk-dark">${p.desc}</p>
                <div class="pt-2 flex flex-wrap gap-2.5">
                    <a href="#lien-he" onclick="selectProductForQuote('${p.name.replace(/'/g, "\\'")}')" class="flex-1 text-center py-2.5 px-4 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white font-semibold text-sm transition-colors">
                        Yêu cầu báo giá sản phẩm này
                    </a>
                    <a href="tel:0984113366" class="py-2.5 px-4 rounded-lg bg-lk-gold hover:bg-lk-goldLight text-white font-semibold text-sm transition-colors">
                        Gọi 0984.113.366
                    </a>
                </div>
            `;
            openModal();
        }

        function selectProductForQuote(productName) {
            closeModal();
            const noteEl = document.getElementById('q-note');
            if (noteEl) {
                noteEl.value = 'Tôi muốn nhận báo giá chi tiết cho: ' + productName;
                noteEl.focus();
            }
        }

        /* -------------------------------------------------------------------
         * 5. DANH MỤC BÀI VIẾT TRANG CHỦ & MODAL ĐỌC BÀI
         * ------------------------------------------------------------------- */
        const posts = [
            {
                id: 1,
                category: 'lk-news',
                categoryLabel: 'Tin tức LK Group',
                date: '18/11/2026',
                title: 'LK Group ký kết mở rộng 300 ha vùng nguyên liệu Dó Bầu bền vững tại Miền Trung',
                excerpt: 'Hợp tác chiến lược giữa LK Group và các hợp tác xã địa phương nhằm chuẩn hóa vùng trồng Dó Bầu gắn với cam kết bao tiêu lâu dài.',
                imgId: '119BaZz8bifYzDw_A4g-FRmTA8DrHvbHP',
                content: 'Tại trung tâm điều phối LK Đà Nẵng, LK Group đã chính thức ký kết thỏa thuận hợp tác phát triển thêm 300 ha vùng nguyên liệu Dó Bầu tại Quảng Trị và Hà Tĩnh. Toàn bộ diện tích được đội ngũ kỹ sư nông học LK Group trực tiếp quy hoạch theo mô hình nông lâm kết hợp, giúp người trồng và nhà đầu tư có nguồn thu ngắn hạn trong khi chờ cây Dó Bầu đạt tuổi cấy tạo trầm sinh học.'
            },
            {
                id: 2,
                category: 'agronomy',
                categoryLabel: 'Cẩm nang nông học',
                date: '12/11/2026',
                title: 'Kỹ thuật lấy ngắn nuôi dài: Xen canh cây dược liệu dưới tán rừng Dó Bầu',
                excerpt: 'Hướng dẫn bố trí mật độ trồng, cải tạo độ tơi xốp của đất và tận dụng ánh sáng tán lá giúp tối ưu hiệu quả kinh tế trên mỗi hecta.',
                imgId: '13BhYGHvShcyP80t-0GPwBNu6Q2oQk9MJ',
                content: 'Trong 3 đến 5 năm đầu khi cây Dó Bầu và cây gỗ quý chưa khép tán, việc trồng xen canh các loại cây dược liệu, hoa màu và cây công nghiệp ngắn ngày giúp giữ ẩm bề mặt đất, hạn chế cỏ dại và mang lại dòng tiền xoay vòng nhanh. Đội ngũ nông học LK Group khuyến nghị bổ sung phân hữu cơ vi sinh định kỳ 2 lần/năm để bảo vệ hệ vi sinh vật đất.'
            },
            {
                id: 3,
                category: 'agarwood',
                categoryLabel: 'Văn hóa & Thị trường Trầm hương',
                date: '05/11/2026',
                title: 'Xu hướng thị trường Trầm hương sạch Việt Nam trên bản đồ xuất khẩu toàn cầu',
                excerpt: 'Nhu cầu tinh dầu trầm và trầm hương tạo bằng công nghệ sinh học an toàn đang tăng mạnh tại Trung Đông, Nhật Bản và Châu Âu.',
                imgId: '1TnW2GjN-LqY3RVCmZ6PwA-kGjGbGHy19',
                content: 'Trầm hương Việt Nam từ lâu được đánh giá cao về tầng hương ngọt sâu và hàm lượng tinh dầu quý. Tuy nhiên, thị trường quốc tế ngày càng yêu cầu nghiêm ngặt về truy xuất nguồn gốc rừng trồng hợp pháp (CITES/FSC) và quy trình tạo trầm không hóa chất. Đây chính là lợi thế cạnh tranh cốt lõi trong chuỗi giá trị khép kín mà LK Group đang xây dựng.'
            },
            {
                id: 4,
                category: 'agronomy',
                categoryLabel: 'Cẩm nang nông học',
                date: '29/10/2026',
                title: 'Quy trình cải tạo đất bạc màu bằng hệ vi sinh và mô hình Agroforestry',
                excerpt: 'Giải pháp phục hồi độ pH, tăng hàm lượng mùn tự nhiên và nâng cao sức chống chịu sâu bệnh cho vườn cây ăn quả lâu năm.',
                imgId: '1BiCYeKK2XCxWcFRtfmKCwL67TMOkWEvq',
                content: 'Áp dụng tại LK Đắk Lắk và nhiều trang trại Tây Nguyên, mô hình nông lâm kết hợp kết hợp thảm thực vật che phủ giúp giảm xói mòn mùa mưa, hạ nhiệt độ đất mùa khô và gia tăng khả năng hấp thụ dinh dưỡng tự nhiên cho cây dài ngày.'
            },
            {
                id: 5,
                category: 'lk-news',
                categoryLabel: 'Tin tức LK Group',
                date: '20/10/2026',
                title: 'Hội thảo đầu tư Farm nông lâm nghiệp bền vững & Tín chỉ Carbon tại Đà Nẵng',
                excerpt: 'Sự kiện quy tụ các chuyên gia nông học và nhà đầu tư thảo luận cơ chế minh bạch, quản trị rủi ro khi đồng hành phát triển trang trại xanh.',
                imgId: '192rWSvPTv5k1ROkd13KuMQZVqg58KAXL',
                content: 'Hội thảo đã giới thiệu chi tiết các gói đầu tư farm bài bản của LK Group, từ khảo sát thực địa, chuẩn hóa quy trình VietGAP/FSC đến tiềm năng gia tăng giá trị từ tín chỉ carbon trong giai đoạn 2026 – 2035.'
            },
            {
                id: 6,
                category: 'agarwood',
                categoryLabel: 'Văn hóa & Thị trường Trầm hương',
                date: '11/10/2026',
                title: 'Cách phân biệt trầm hương sinh học sạch và trầm ép dầu hóa chất trên thị trường',
                excerpt: 'Những dấu hiệu nhận biết qua vân dầu tự nhiên, mùi hương khi đốt và chứng từ truy xuất nguồn gốc từ nhà sản xuất uy tín.',
                imgId: '1t1xBbZKO6oBPTshGh1sIAfVUEP6eOSdT',
                content: 'Trầm hương tạo bằng phương pháp sinh học tự nhiên có đường vân dầu xen kẽ thớ gỗ hài hòa, hương thơm dịu nhẹ thanh khiết khi chưa đốt và tỏa khói thơm ấm dễ chịu khi thưởng trầm, không gây cay mắt hay mùi hắc nồng như hàng tẩm ướp hóa chất.'
            }
        ];

        function filterPosts(cat) {
            document.querySelectorAll('.post-cat-btn').forEach(btn => {
                if (btn.dataset.cat === cat) {
                    btn.classList.add('bg-lk-green', 'text-white');
                    btn.classList.remove('bg-lk-greenSoft', 'text-lk-dark');
                } else {
                    btn.classList.remove('bg-lk-green', 'text-white');
                    btn.classList.add('bg-lk-greenSoft', 'text-lk-dark');
                }
            });

            const filtered = cat === 'all' ? posts : posts.filter(p => p.category === cat);
            const grid = document.getElementById('posts-grid');
            if (!grid) return;

            grid.innerHTML = filtered.map(post => `
                <article class="flatsome-card bg-white rounded-2xl border border-lk-border overflow-hidden flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-lk-greenSoft">
                        <img
                            src="https://drive.google.com/thumbnail?id=${post.imgId}&sz=w800"
                            data-fallback="https://lh3.googleusercontent.com/d/${post.imgId}"
                            alt="${post.title}"
                            class="w-full h-full object-cover"
                            onerror="handleImgError(this, 'TIN+TUC+LK')"
                        >
                    </div>
                    <div class="p-4 sm:p-5 flex-1 flex flex-col">
                        <div class="flex items-center justify-between gap-2 text-[11px] font-semibold text-lk-gold mb-2">
                            <span>${post.categoryLabel}</span>
                            <span class="text-lk-muted font-normal">${post.date}</span>
                        </div>
                        <h3 class="text-sm sm:text-base font-bold text-lk-dark leading-snug mb-2">
                            ${post.title}
                        </h3>
                        <p class="text-xs sm:text-sm text-lk-muted leading-relaxed flex-1">
                            ${post.excerpt}
                        </p>
                        <button type="button" onclick="openPostModal(${post.id})" class="mt-4 inline-flex items-center text-xs sm:text-sm font-semibold text-lk-green hover:text-lk-gold transition-colors text-left">
                            Đọc chi tiết →
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function openPostModal(id) {
            const post = posts.find(item => item.id === id);
            if (!post) return;
            document.getElementById('modal-title').textContent = post.title;
            document.getElementById('modal-body').innerHTML = `
                <div class="text-xs font-semibold text-lk-gold">${post.categoryLabel} • ${post.date}</div>
                <div class="rounded-xl overflow-hidden aspect-[16/10] bg-lk-greenSoft border border-lk-border">
                    <img src="https://drive.google.com/thumbnail?id=${post.imgId}&sz=w900" data-fallback="https://lh3.googleusercontent.com/d/${post.imgId}" alt="${post.title}" class="w-full h-full object-cover" onerror="handleImgError(this, 'LK+GROUP')">
                </div>
                <p class="text-sm font-medium text-lk-dark leading-relaxed">${post.excerpt}</p>
                <p class="text-sm text-lk-muted leading-relaxed">${post.content}</p>
                <div class="pt-2 border-t border-lk-border flex justify-end">
                    <a href="#lien-he" onclick="closeModal()" class="px-4 py-2 rounded-lg bg-lk-green hover:bg-lk-greenLight text-white text-xs font-semibold transition-colors">
                        Liên hệ chuyên gia LK Group
                    </a>
                </div>
            `;
            openModal();
        }

        /* -------------------------------------------------------------------
         * 6. MODAL CHUNG & FORM BÁO GIÁ (KHÔNG DÙNG ALERT)
         * ------------------------------------------------------------------- */
        const modal = document.getElementById('detail-modal');
        function openModal() {
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }
        function closeModal() {
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
        }
        modal.addEventListener('click', (e) => {
            if (e.target === modal) closeModal();
        });
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                closeModal();
                closeMobileMenu();
            }
        });

        // Xử lý gửi form yêu cầu và báo giá ngay tại trang chủ
        const quoteForm = document.getElementById('quote-form');
        const quoteFeedback = document.getElementById('quote-feedback');

        quoteForm.addEventListener('submit', function (e) {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            const service = document.getElementById('q-service').value;

            if (!name || !phone) {
                quoteFeedback.className = 'p-4 rounded-xl bg-red-50 border border-red-200 text-sm text-red-700 font-medium';
                quoteFeedback.textContent = 'Vui lòng nhập đầy đủ Họ tên và Số điện thoại để LK Group liên hệ báo giá.';
                return;
            }

            quoteFeedback.className = 'p-4 rounded-xl bg-lk-greenSoft border border-lk-green/30 text-sm text-lk-green font-medium';
            quoteFeedback.innerHTML = 'Cảm ơn <strong>' + name + '</strong>! LK GROUP đã tiếp nhận yêu cầu <em>"' + service + '"</em> qua số <strong>' + phone + '</strong>. Chuyên viên tư vấn sẽ liên hệ lại sớm nhất (Hotline hỗ trợ: 0984.113.366).';
            quoteForm.reset();
        });

        // Khởi chạy toàn bộ nội dung khi tải trang
        window.onload = function () {
            renderProducts();
            filterPosts('all');
            updateBannerUI();
            restartAutoSlide();
        };
    </script>
</body>
</html>

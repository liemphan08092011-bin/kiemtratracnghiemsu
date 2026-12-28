<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lịch sử 10 – Flashcard Quiz (2026 – 2027)</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Playfair Display (Serif lịch sử) & Inter (Sans-serif hiện đại) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,600&display=swap" rel="stylesheet">
  <!-- Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            serif: ['"Playfair Display"', 'serif'],
          },
          colors: {
            cream: {
              50: '#FDFBF7',
              100: '#F7F3EB',
              200: '#EFE8DB',
              300: '#E2D6C1',
            },
            ink: {
              700: '#4A4036',
              800: '#2E2620',
              900: '#1A1512',
            },
            terracotta: {
              500: '#C2593F',
              600: '#A6462F',
              700: '#8C3824',
            }
          }
        }
      }
    }
  </script>
  <style>
    body {
      background-color: #F7F3EB;
      color: #1A1512;
      font-family: 'Inter', sans-serif;
      background-image: radial-gradient(#E2D6C1 0.75px, transparent 0.75px);
      background-size: 20px 20px;
    }
    .card-enter {
      animation: cardSlideIn 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
    @keyframes cardSlideIn {
      from {
        opacity: 0;
        transform: translateY(18px) scale(0.985);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }
    .streak-pop {
      animation: pop 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    @keyframes pop {
      0% { transform: scale(1); }
      50% { transform: scale(1.25); }
      100% { transform: scale(1); }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-between p-4 sm:p-6 antialiased selection:bg-terracotta-500/20">

  <!-- MAIN APP WRAPPER -->
  <div class="w-full max-w-3xl flex-1 flex flex-col justify-center">

    <!-- ================================================================
         1. MÀN HÌNH BẮT ĐẦU (WELCOME SCREEN)
         ================================================================ -->
    <section id="welcomeScreen" class="card-enter bg-cream-50 rounded-3xl border border-cream-300 shadow-xl p-6 sm:p-10 text-center relative overflow-hidden">
      <!-- Decorative top line -->
      <div class="absolute top-0 left-0 right-0 h-2 bg-gradient-to-r from-amber-700 via-terracotta-500 to-amber-700"></div>

      <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-cream-200 text-terracotta-600 mb-5 shadow-inner border border-cream-300">
        <i class="fa-solid fa-landmark text-2xl"></i>
      </div>

      <p class="text-xs font-bold uppercase tracking-[0.2em] text-terracotta-600 mb-2">Cuối Học Kì I • Năm Học 2026 – 2027</p>
      <h1 class="font-serif text-3xl sm:text-4xl font-extrabold text-ink-900 leading-tight mb-3">
        Ôn Tập Lịch Sử 10
      </h1>
      <p class="text-sm sm:text-base text-ink-700 max-w-lg mx-auto mb-8 leading-relaxed">
        Trải nghiệm học tập kiểu <strong>Flashcard từng câu một</strong>. Tích hợp phản hồi tức thì, chuỗi <strong>Streak 🔥</strong> và phím tắt bàn phím tiện lợi.
      </p>

      <!-- Mode Selector -->
      <div class="text-left max-w-md mx-auto mb-6">
        <label class="block text-xs font-bold uppercase tracking-wider text-ink-700 mb-3">Chọn nội dung ôn tập:</label>
        <div class="grid grid-cols-1 gap-2.5">
          <label class="cursor-pointer">
            <input type="radio" name="quizMode" value="all" checked class="peer sr-only" />
            <div class="flex items-center justify-between p-3.5 rounded-xl border-2 border-cream-300 bg-white peer-checked:border-terracotta-500 peer-checked:bg-terracotta-500/5 transition">
              <div class="flex items-center gap-3">
                <span class="w-8 h-8 rounded-lg bg-cream-100 text-ink-800 flex items-center justify-center font-bold text-sm"><i class="fa-solid fa-layer-group"></i></span>
                <div>
                  <p class="font-bold text-sm text-ink-900">Tất cả (28 câu)</p>
                  <p class="text-xs text-ink-700">23 câu trắc nghiệm + 5 câu đúng/sai</p>
                </div>
              </div>
              <i class="fa-solid fa-circle-check text-terracotta-500 opacity-0 peer-checked:opacity-100 transition text-lg"></i>
            </div>
          </label>

          <label class="cursor-pointer">
            <input type="radio" name="quizMode" value="mc" class="peer sr-only" />
            <div class="flex items-center justify-between p-3.5 rounded-xl border-2 border-cream-300 bg-white peer-checked:border-terracotta-500 peer-checked:bg-terracotta-500/5 transition">
              <div class="flex items-center gap-3">
                <span class="w-8 h-8 rounded-lg bg-cream-100 text-ink-800 flex items-center justify-center font-bold text-sm"><i class="fa-solid fa-list-ol"></i></span>
                <div>
                  <p class="font-bold text-sm text-ink-900">Chỉ Trắc nghiệm (23 câu)</p>
                  <p class="text-xs text-ink-700">Phần I – 4 phương án A, B, C, D</p>
                </div>
              </div>
              <i class="fa-solid fa-circle-check text-terracotta-500 opacity-0 peer-checked:opacity-100 transition text-lg"></i>
            </div>
          </label>

          <label class="cursor-pointer">
            <input type="radio" name="quizMode" value="tf" class="peer sr-only" />
            <div class="flex items-center justify-between p-3.5 rounded-xl border-2 border-cream-300 bg-white peer-checked:border-terracotta-500 peer-checked:bg-terracotta-500/5 transition">
              <div class="flex items-center gap-3">
                <span class="w-8 h-8 rounded-lg bg-cream-100 text-ink-800 flex items-center justify-center font-bold text-sm"><i class="fa-solid fa-check-double"></i></span>
                <div>
                  <p class="font-bold text-sm text-ink-900">Chỉ Đúng – Sai (5 câu)</p>
                  <p class="text-xs text-ink-700">Phần II – Tư liệu lịch sử & 4 nhận định</p>
                </div>
              </div>
              <i class="fa-solid fa-circle-check text-terracotta-500 opacity-0 peer-checked:opacity-100 transition text-lg"></i>
            </div>
          </label>
        </div>

        <!-- Shuffle Option -->
        <label class="flex items-center gap-3 mt-5 p-3 rounded-xl bg-cream-100 border border-cream-300 cursor-pointer select-none hover:bg-cream-200/70 transition">
          <input type="checkbox" id="shuffleToggle" class="w-5 h-5 accent-terracotta-500 rounded cursor-pointer" />
          <span class="text-sm font-medium text-ink-800"><i class="fa-solid fa-shuffle mr-1.5 text-terracotta-600"></i>Trộn ngẫu nhiên thứ tự câu hỏi</span>
        </label>
      </div>

      <!-- Start Button -->
      <button onclick="startQuiz()" class="w-full max-w-md py-4 rounded-2xl bg-terracotta-500 hover:bg-terracotta-600 text-white font-bold text-base shadow-lg shadow-terracotta-500/25 transition transform active:scale-95 flex items-center justify-center gap-2 mx-auto cursor-pointer">
        <span>Bắt đầu ngay</span>
        <i class="fa-solid fa-arrow-right"></i>
      </button>

      <p class="text-[11px] text-ink-700/70 mt-5">
        Mẹo bàn phím: Nhấn <kbd class="px-1.5 py-0.5 rounded bg-cream-200 border border-cream-300 font-mono text-[10px]">1-4</kbd> hoặc <kbd class="px-1.5 py-0.5 rounded bg-cream-200 border border-cream-300 font-mono text-[10px]">A-D</kbd> để chọn • Nhấn <kbd class="px-1.5 py-0.5 rounded bg-cream-200 border border-cream-300 font-mono text-[10px]">Enter</kbd> để sang câu tiếp
      </p>
    </section>

    <!-- ================================================================
         2. MÀN HÌNH LÀM BÀI (STEP-BY-STEP QUIZ SCREEN)
         ================================================================ -->
    <section id="quizScreen" class="hidden flex-col gap-4">
      <!-- Top Bar -->
      <div class="flex items-center justify-between gap-3 bg-cream-50/90 backdrop-blur border border-cream-300 rounded-2xl px-4 py-3 shadow-sm">
        <div class="flex items-center gap-2">
          <button onclick="goBackQuestion()" id="prevBtn" class="w-9 h-9 rounded-xl bg-cream-100 hover:bg-cream-200 text-ink-800 border border-cream-300 flex items-center justify-center transition disabled:opacity-40 cursor-pointer" title="Quay lại câu trước">
            <i class="fa-solid fa-chevron-left text-sm"></i>
          </button>
          <button onclick="confirmExit()" class="px-3 py-1.5 rounded-xl bg-cream-100 hover:bg-rose-50 hover:text-rose-700 hover:border-rose-200 text-ink-700 border border-cream-300 text-xs font-semibold transition cursor-pointer">
            <i class="fa-solid fa-xmark mr-1"></i>Thoát
          </button>
        </div>

        <!-- Question Counter -->
        <div class="text-xs sm:text-sm font-bold text-ink-800 tracking-wide">
          Câu <span id="currentIndexLabel" class="text-terracotta-600 text-base">1</span> / <span id="totalQuestionsLabel">28</span>
        </div>

        <!-- Streak Counter -->
        <div id="streakBadge" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-amber-100 border border-amber-300 text-amber-900 font-bold text-xs shadow-sm">
          <span>🔥</span>
          <span id="streakCount">0</span>
        </div>
      </div>

      <!-- Smooth Progress Bar -->
      <div class="w-full h-2.5 bg-cream-200 rounded-full overflow-hidden border border-cream-300/60">
        <div id="quizProgressBar" class="h-full bg-gradient-to-r from-amber-600 to-terracotta-500 rounded-full transition-all duration-500 ease-out" style="width: 0%;"></div>
      </div>

      <!-- Question Card Container -->
      <div id="questionCard" class="card-enter bg-cream-50 rounded-3xl border border-cream-300 shadow-xl p-5 sm:p-8">
        <!-- Rendered dynamically by JS -->
      </div>
    </section>

    <!-- ================================================================
         3. MÀN HÌNH KẾT QUẢ (RESULT SCREEN)
         ================================================================ -->
    <section id="resultScreen" class="hidden card-enter bg-cream-50 rounded-3xl border border-cream-300 shadow-xl p-6 sm:p-10 text-center relative overflow-hidden">
      <div class="absolute top-0 left-0 right-0 h-2 bg-gradient-to-r from-emerald-600 via-amber-500 to-terracotta-500"></div>

      <div class="inline-flex items-center justify-center w-20 h-20 rounded-full bg-amber-100 text-amber-600 text-4xl mb-4 shadow-inner border border-amber-200">
        <i id="resultTrophy" class="fa-solid fa-trophy"></i>
      </div>

      <h2 id="resultTitle" class="font-serif text-3xl sm:text-4xl font-extrabold text-ink-900 mb-2">Xuất Sắc!</h2>
      <p id="resultSubtitle" class="text-sm sm:text-base text-ink-700 mb-7">Bạn đã hoàn thành toàn bộ bài ôn tập Lịch sử 10.</p>

      <!-- Score & Stats Grid -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 mb-8">
        <div class="bg-white rounded-2xl border border-cream-300 p-4 shadow-sm">
          <p class="text-[11px] font-bold uppercase tracking-wider text-ink-700/70 mb-1">Điểm số</p>
          <p id="resultScore" class="font-serif text-3xl font-extrabold text-terracotta-600">0.0</p>
          <p class="text-[11px] text-ink-700/60">Thang điểm 10</p>
        </div>
        <div class="bg-white rounded-2xl border border-cream-300 p-4 shadow-sm">
          <p class="text-[11px] font-bold uppercase tracking-wider text-emerald-700 mb-1">Đúng</p>
          <p id="resultCorrect" class="font-serif text-3xl font-extrabold text-emerald-600">0</p>
          <p class="text-[11px] text-ink-700/60">Câu / lượt đạt</p>
        </div>
        <div class="bg-white rounded-2xl border border-cream-300 p-4 shadow-sm">
          <p class="text-[11px] font-bold uppercase tracking-wider text-rose-700 mb-1">Sai</p>
          <p id="resultWrong" class="font-serif text-3xl font-extrabold text-rose-600">0</p>
          <p class="text-[11px] text-ink-700/60">Cần ôn lại</p>
        </div>
        <div class="bg-white rounded-2xl border border-cream-300 p-4 shadow-sm">
          <p class="text-[11px] font-bold uppercase tracking-wider text-amber-700 mb-1">Max Streak</p>
          <p class="font-serif text-3xl font-extrabold text-amber-600"><span id="resultMaxStreak">0</span> 🔥</p>
          <p class="text-[11px] text-ink-700/60">Đúng liên tiếp</p>
        </div>
      </div>

      <!-- Action Buttons -->
      <div class="flex flex-col sm:flex-row gap-3 justify-center max-w-lg mx-auto">
        <button id="retryWrongBtn" onclick="retryWrongQuestions()" class="hidden flex-1 py-3.5 px-5 rounded-2xl bg-terracotta-500 hover:bg-terracotta-600 text-white font-bold text-sm shadow-lg shadow-terracotta-500/20 transition flex items-center justify-center gap-2 cursor-pointer">
          <i class="fa-solid fa-rotate-right"></i> Ôn lại câu làm sai (<span id="wrongCountBtn">0</span>)
        </button>
        <button onclick="returnToWelcome()" class="flex-1 py-3.5 px-5 rounded-2xl bg-ink-900 hover:bg-ink-800 text-cream-50 font-bold text-sm shadow-md transition flex items-center justify-center gap-2 cursor-pointer">
          <i class="fa-solid fa-house"></i> Làm lại từ đầu
        </button>
      </div>
    </section>

  </div>

  <!-- Footer -->
  <footer class="mt-6 text-center text-xs text-ink-700/60">
    Đề cương ôn tập Lịch sử 10 • Cuối học kì I (2026 – 2027)
  </footer>

  <!-- Exit Confirmation Modal -->
  <div id="exitModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ink-900/60 backdrop-blur-sm p-4">
    <div class="bg-cream-50 rounded-3xl border border-cream-300 max-w-sm w-full p-6 shadow-2xl text-center">
      <div class="w-12 h-12 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-3 text-xl">
        <i class="fa-solid fa-right-from-bracket"></i>
      </div>
      <h3 class="font-serif text-xl font-bold text-ink-900 mb-2">Thoát phiên ôn tập?</h3>
      <p class="text-sm text-ink-700 mb-6">Tiến độ hiện tại của bạn sẽ không được lưu lại.</p>
      <div class="flex gap-3">
        <button onclick="closeExitModal()" class="flex-1 py-2.5 rounded-xl border border-cream-300 bg-white text-ink-800 font-semibold text-sm hover:bg-cream-100 transition cursor-pointer">Ở lại</button>
        <button onclick="returnToWelcome()" class="flex-1 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm shadow-sm transition cursor-pointer">Thoát</button>
      </div>
    </div>
  </div>

  <!-- SCRIPT -->
  <script>
    // =========================================================================
    // 1. DỮ LIỆU ĐỀ THI (CHÍNH XÁC 100%)
    // =========================================================================
    const mcData = [
      {
        type: 'mc', id: 'mc1', label: 'Phần I – Câu 1',
        question: 'Hệ thống chữ cái La-tinh đang được sử dụng phổ biến trên thế giới hiện nay bắt nguồn từ thành tựu của nền văn minh',
        options: { A: 'Hy Lạp – La Mã cổ đại.', B: 'Trung Hoa cổ đại.', C: 'Ai Cập cổ đại.', D: 'Ấn Độ cổ đại.' },
        answer: 'A'
      },
      {
        type: 'mc', id: 'mc2', label: 'Phần I – Câu 2',
        question: 'Hai bộ sử thi nổi tiếng của văn học Hy Lạp cổ đại gắn với tên tuổi nhà thơ Hô-me là gì?',
        options: { A: 'Tam quốc diễn nghĩa và Hồng lâu mộng.', B: 'Thần khúc và Đôn Ki-hô-tê.', C: 'Ma-ha-bha-ra-ta và Ra-ma-y-a-na.', D: 'Sử thi I-li-át và Sử thi Ô-đi-xê.' },
        answer: 'D'
      },
      {
        type: 'mc', id: 'mc3', label: 'Phần I – Câu 3',
        question: 'Ý nghĩa lịch sử của phong trào Văn hóa Phục hưng ở Tây Âu (thế kỉ XIV – XVII) là gì?',
        options: { A: 'Khôi phục nguyên vẹn văn hóa Hy Lạp – La Mã.', B: 'Xóa bỏ mọi bất bình đẳng trong xã hội thành thị.', C: 'Lật đổ hoàn toàn chế độ phong kiến ở Tây Âu.', D: 'Mở đường cho sự phát triển của văn hóa châu Âu.' },
        answer: 'D'
      },
      {
        type: 'mc', id: 'mc4', label: 'Phần I – Câu 4',
        illustration: 'great_wall',
        caption: 'Vạn Lý Trường Thành – Nguồn: SGK Lịch sử 10, trang 28',
        question: 'Công trình kiến trúc của nền văn minh Trung Hoa thời cổ – trung đại trong hình ảnh được xây dựng nhằm mục đích gì?',
        options: {
          A: 'Làm lăng tẩm an táng các bậc vua chúa và hoàng tộc qua nhiều triều đại.',
          B: 'Phục vụ hoạt động giao thương đường thủy và vận chuyển lương thực nội địa.',
          C: 'Phòng thủ quân sự, ngăn chặn các cuộc tấn công từ bên ngoài vào lãnh thổ.',
          D: 'Làm cung điện thiết triều và nơi ở của các hoàng đế phong kiến Trung Hoa.'
        },
        answer: 'C'
      },
      {
        type: 'mc', id: 'mc5', label: 'Phần I – Câu 5',
        question: 'Công trình kiến trúc nào là thành tựu tiêu biểu của nền văn minh La Mã cổ đại?',
        options: { A: 'Kim tự tháp Gi-dê.', B: 'Đền Pác-tê-nông.', C: 'Đấu trường Cô-li-dê.', D: 'Vạn Lý Trường Thành.' },
        answer: 'C'
      },
      {
        type: 'mc', id: 'mc6', label: 'Phần I – Câu 6',
        question: 'Trong lĩnh vực khoa học tự nhiên, nhà toán học Ơ-clít nổi tiếng với đóng góp tiêu biểu nào?',
        options: { A: 'Tìm ra định luật vạn vật hấp dẫn.', B: 'Xây dựng thuyết tương đối hẹp.', C: 'Phát minh ra động cơ máy hơi nước.', D: 'Đặt nền móng cho hình học phẳng.' },
        answer: 'D'
      },
      {
        type: 'mc', id: 'mc7', label: 'Phần I – Câu 7',
        question: 'Nền văn minh Ấn Độ thời cổ – trung đại là quê hương của những tôn giáo lớn nào?',
        options: { A: 'Hin-đu giáo và Phật giáo.', B: 'Do Thái giáo và Pháp gia.', C: 'Đạo giáo và Nho giáo.', D: 'Ki-tô giáo và Hồi giáo.' },
        answer: 'A'
      },
      {
        type: 'mc', id: 'mc8', label: 'Phần I – Câu 8',
        question: 'Công trình kiến trúc nào sau đây là biểu tượng đặc trưng của văn minh Ai Cập cổ đại?',
        options: { A: 'Đền thờ Pác-tê-nông.', B: 'Quần thể Kim tự tháp.', C: 'Đấu trường Cô-li-dê.', D: 'Vạn Lý Trường Thành.' },
        answer: 'B'
      },
      {
        type: 'mc', id: 'mc9', label: 'Phần I – Câu 9',
        illustration: 'venus',
        caption: 'Tượng Thần Vệ Nữ thành Mi-lô – Nguồn: SGK Lịch sử 10, trang 33',
        question: 'Tác phẩm Thần Vệ Nữ thành Mi-lô là thành tựu tiêu biểu của cư dân Hy Lạp cổ đại trên lĩnh vực nào?',
        options: { A: 'Hội họa.', B: 'Văn học.', C: 'Kiến trúc.', D: 'Điêu khắc.' },
        answer: 'D'
      },
      {
        type: 'mc', id: 'mc10', label: 'Phần I – Câu 10',
        question: 'Hệ thống chữ số từ 0 đến 9 mà nhân loại sử dụng rộng rãi ngày nay có nguồn gốc từ văn minh',
        options: { A: 'Ấn Độ cổ – trung đại.', B: 'Lưỡng Hà thời cổ đại.', C: 'Trung Hoa cổ – trung đại.', D: 'Ai Cập thời cổ đại.' },
        answer: 'A'
      },
      {
        type: 'mc', id: 'mc11', label: 'Phần I – Câu 11',
        question: 'Nhà bác học Ác-si-mét của Hy Lạp cổ đại có đóng góp tiêu biểu nào về vật lý và toán học?',
        options: {
          A: 'Phát minh ra bóng đèn điện sợi đốt và mạng lưới điện xoay chiều.',
          B: 'Đưa ra nguyên lý đòn bẩy, lực đẩy chất lỏng và phương pháp tính gần đúng số π.',
          C: 'Tìm ra tia X và nghiên cứu hiện tượng phóng xạ tự nhiên của chất.',
          D: 'Sáng chế ra động cơ đốt trong phục vụ cho ngành giao thông vận tải.'
        },
        answer: 'B'
      },
      {
        type: 'mc', id: 'mc12', label: 'Phần I – Câu 12',
        question: 'Phong trào Văn hóa Phục hưng thực chất là sự "phục hưng" những giá trị cốt lõi nào sau đây?',
        options: {
          A: 'Sao chép nguyên xi hệ thống giáo lý thần học kinh viện thời kỳ trung cổ.',
          B: 'Làm sống lại tinh hoa Hy Lạp – La Mã cổ đại gắn với tinh thần nhân văn mới.',
          C: 'Quay trở lại đời sống săn bắt hái lượm và công xã thị tộc thời tiền sử.',
          D: 'Khôi phục chế độ phong kiến trung cổ và quyền lực tuyệt đối của Giáo hội.'
        },
        answer: 'B'
      },
      {
        type: 'mc', id: 'mc13', label: 'Phần I – Câu 13',
        question: 'Bộ tác phẩm sử học đồ sộ đặt nền móng cho nền sử học Trung Hoa cổ đại do Tư Mã Thiên biên soạn là gì?',
        options: { A: 'Hán thư.', B: 'Chiến quốc.', C: 'Sử ký.', D: 'Xuân Thu.' },
        answer: 'C'
      },
      {
        type: 'mc', id: 'mc14', label: 'Phần I – Câu 14',
        question: 'Trường phái tư tưởng nào ở Trung Hoa cổ đại đề cao đạo đức, trật tự xã hội và phép tắc lễ nghĩa?',
        options: { A: 'Pháp gia.', B: 'Đạo gia.', C: 'Nho gia.', D: 'Mặc gia.' },
        answer: 'C'
      },
      {
        type: 'mc', id: 'mc15', label: 'Phần I – Câu 15',
        question: 'Thành tựu nào thuộc lĩnh vực hội họa của văn minh Tây Âu thời Phục hưng?',
        options: { A: 'Tiểu thuyết Đôn Ki-hô-tê.', B: 'Bức tranh Nàng Mô-na Li-sa.', C: 'Vở bi kịch Rô-mê-ô và Giu-li-ét.', D: 'Tác phẩm thơ Thần khúc.' },
        answer: 'B'
      },
      {
        type: 'mc', id: 'mc16', label: 'Phần I – Câu 16',
        question: 'Tác phẩm Đôn Ki-hô-tê (Don Quixote) của nhà văn Xéc-van-téc thuộc trào lưu văn học nào sau đây?',
        options: { A: 'Văn học thời Phục hưng.', B: 'Văn học hiện thực mới.', C: 'Sử thi Hy Lạp cổ đại.', D: 'Thơ Đường Trung Hoa.' },
        answer: 'A'
      },
      {
        type: 'mc', id: 'mc17', label: 'Phần I – Câu 17',
        question: '"Tứ đại phát minh" nổi tiếng của nền văn minh Trung Hoa thời cổ – trung đại bao gồm những gì?',
        options: {
          A: 'Giấy, kỹ thuật in, la bàn, thuốc súng.',
          B: 'La bàn, đồng hồ cơ, kính viễn vọng, giấy.',
          C: 'Kỹ thuật in, thuốc súng, tên lửa, đồng hồ.',
          D: 'Giấy, bàn tính gỗ, lịch mặt trời, la bàn.'
        },
        answer: 'A'
      },
      {
        type: 'mc', id: 'mc18', label: 'Phần I – Câu 18',
        question: 'Kiến trúc tiêu biểu của văn minh Ấn Độ thời cổ – trung đại chịu ảnh hưởng đậm nét của yếu tố nào?',
        options: {
          A: 'Các tổ hợp công trình nhà cao tầng sử dụng kỹ thuật kết cấu khung thép.',
          B: 'Các công trình pháo đài phòng thủ quân sự mang đậm phong cách châu Âu.',
          C: 'Tôn giáo và tín ngưỡng qua các chùa tháp Phật giáo, đền Hin-đu và lăng mộ.',
          D: 'Kiến trúc nhà sàn bằng gỗ truyền thống của cư dân vùng duyên hải nhiệt đới.'
        },
        answer: 'C'
      },
      {
        type: 'mc', id: 'mc19', label: 'Phần I – Câu 19',
        question: 'Điểm nổi bật trong đời sống tư tưởng của cư dân Hy Lạp – La Mã thời cổ đại là sự',
        options: {
          A: 'hình thành hai trường phái triết học duy vật và duy tâm.',
          B: 'chi phối hoàn toàn bởi các học thuyết từ phương Đông.',
          C: 'độc tôn tuyệt đối của giáo lí Ki-tô giáo trong đời sống.',
          D: 'thần thánh hóa quyền lực tối cao của các vị hoàng đế.'
        },
        answer: 'A'
      },
      {
        type: 'mc', id: 'mc20', label: 'Phần I – Câu 20',
        question: 'Thành tựu nào thuộc lĩnh vực toán học của cư dân phương Đông thời cổ – trung đại?',
        options: {
          A: 'Định lí Ta-lét và định lí Pi-ta-go.',
          B: 'Hệ ghi số La Mã.',
          C: 'Hệ đếm thập phân và phát minh ra số 0.',
          D: 'Định lí Ác-si-mét và định lí Ơ-clít.'
        },
        answer: 'C'
      },
      {
        type: 'mc', id: 'mc21', label: 'Phần I – Câu 21',
        question: 'Loại hình chữ viết cổ nhất được biết đến của Trung Hoa là chữ giáp cốt, thường khắc trên vật liệu nào?',
        options: { A: 'Giấy dó và các thẻ tre nứa.', B: 'Vỏ cây ô-liu và lá cọ khô.', C: 'Phiến đá bazan và cột đồng.', D: 'Mai rùa và các loại xương thú.' },
        answer: 'D'
      },
      {
        type: 'mc', id: 'mc22', label: 'Phần I – Câu 22',
        question: 'Sự kiện thể thao nào bắt nguồn từ Hy Lạp cổ đại và được duy trì tổ chức định kỳ 4 năm một lần?',
        options: { A: 'Đại hội thể thao châu Á.', B: 'Thế vận hội Ô-lim-píc cổ đại.', C: 'Giải đua xe Công thức 1.', D: 'Giải vô địch bóng đá.' },
        answer: 'B'
      },
      {
        type: 'mc', id: 'mc23', label: 'Phần I – Câu 23',
        question: 'Trong nền văn minh Ai Cập cổ đại, tác phẩm nào sau đây là thành tựu tiêu biểu của nghệ thuật điêu khắc?',
        options: {
          A: 'Bức tranh Nàng Mô-na Li-sa và tượng Đa-vít.',
          B: 'Tượng Thần Vệ Nữ thành Mi-lô và tượng lực sĩ ném đĩa.',
          C: 'Tượng Phật bằng đá ở hang động A-gian-ta.',
          D: 'Tượng Nhân sư ở Gi-dê và tượng bán thân Hoàng hậu Nê-phéc-ti-ti.'
        },
        answer: 'D'
      }
    ];

    const tfData = [
      {
        type: 'tf', id: 'tf1', label: 'Phần II – Câu 1 (Đúng – Sai)',
        source: `"Những giá trị về lịch sử và văn hóa của mỗi dân tộc, của toàn nhân loại là nguồn tài nguyên quý báu của du lịch, đặc biệt là du lịch văn hóa... Trong mối quan hệ tương tác hai chiều, du lịch phát triển góp phần thúc đẩy bảo vệ di sản văn hóa, di tích lịch sử của các quốc gia. Nhu cầu tham quan, tìm hiểu, trải nghiệm của du khách thôi thúc các cấp chính quyền và nhân dân quan tâm hơn đến việc gìn giữ, bảo tồn, phục dựng và phát huy những giá trị của di tích, di sản. Đó là sự chăm lo bảo tồn và phát huy nguồn lực cốt lõi cho sự phát triển bền vững, hiệu quả của ngành du lịch nói chung và du lịch văn hóa nói riêng."`,
        citation: '(Sách giáo khoa Lịch sử 10, NXB Giáo dục Việt Nam, tr. 19–20)',
        items: [
          { key: 'a', text: 'Tài nguyên du lịch văn hóa chỉ bao gồm các di sản vật thể và phi vật thể có nguồn gốc từ quá khứ xa xưa, không bao gồm các công trình lao động sáng tạo của con người.', answer: false },
          { key: 'b', text: 'Việc bảo tồn và phát huy giá trị di sản văn hóa không chỉ mang ý nghĩa gìn giữ bản sắc dân tộc mà còn là điều kiện tiên quyết để đảm bảo sự phát triển bền vững của ngành du lịch.', answer: true },
          { key: 'c', text: 'Nguồn doanh thu từ hoạt động du lịch là cơ sở tài chính duy nhất để các quốc gia thực hiện công tác sưu tầm, nghiên cứu và phục dựng di sản văn hóa.', answer: false },
          { key: 'd', text: 'Sự phát triển của du lịch văn hóa đã tạo ra một cơ chế kinh tế – xã hội mang tính chất "tự nuôi dưỡng", giúp các giá trị lịch sử vừa tạo ra lợi nhuận, vừa có thêm nguồn lực để tái đầu tư và bảo tồn.', answer: true }
        ]
      },
      {
        type: 'tf', id: 'tf2', label: 'Phần II – Câu 2 (Đúng – Sai)',
        source: `<strong>Tư liệu 1:</strong> Tài nguyên du lịch văn hóa bao gồm di tích lịch sử – văn hóa, di tích lịch sử cách mạng, khảo cổ, kiến trúc; giá trị văn hóa truyền thống, lễ hội, văn nghệ dân gian và các giá trị văn hóa khác, công trình lao động sáng tạo của con người có thể được sử dụng cho mục đích du lịch.<br/><span class="text-xs text-ink-700/80 block mt-1 mb-3">(Theo Luật Du lịch năm 2010)</span><strong>Tư liệu 2:</strong> Du lịch là một lĩnh vực tăng trưởng tiềm năng cho nền kinh tế châu Âu, tạo ra hơn 10% GDP của EU và sử dụng lực lượng lao động khoảng hơn 10 triệu người. Các khía cạnh văn hóa chiếm khoảng 40% trong giá trị du lịch ở châu Âu. Di sản độc đáo bao gồm: bảo tàng, nhà hát, di tích khảo cổ học và các thành phố lịch sử… đã khiến châu lục này trở thành điểm du lịch chính.<br/><span class="text-xs text-ink-700/80 block mt-1">(Theo Phơxt Glô – bơn Vi – da, Di sản độc đáo của châu Âu khiến châu lục này trở thành điểm đến du lịch chính, tháng 3/2018)</span>`,
        citation: '',
        items: [
          { key: 'a', text: 'Điểm chung của cả hai đoạn tư liệu trên là đều đề cập đến giá trị của lịch sử – văn hóa phục vụ cho sự phát triển của ngành du lịch.', answer: true },
          { key: 'b', text: 'Luật Du lịch Việt Nam năm 2010 quy định tài nguyên du lịch văn hóa bao gồm cả di sản văn hóa vật thể và phi vật thể.', answer: true },
          { key: 'c', text: 'Theo quy định của Luật Du lịch Việt Nam năm 2010 thì chùa Bái Đính (Ninh Bình), chùa Tam Chúc (Hà Nam) có thể được xếp vào tài nguyên du lịch văn hóa.', answer: true },
          { key: 'd', text: 'Theo tác giả Phơxt Glô – bơn Vi – da, tài nguyên du lịch văn hóa chiếm tỉ trọng gần như tuyệt đối trong giá trị du lịch ở châu Âu.', answer: false }
        ]
      },
      {
        type: 'tf', id: 'tf3', label: 'Phần II – Câu 3 (Đúng – Sai)',
        source: `"Ấn Độ đã cho chúng ta những món quà như môn ngữ pháp và luận lí, triết học và ngụ ngôn, thuật thôi miên và chơi cờ, trên tất cả là các chữ số và hệ thống thập phân,... Ấn Độ dạy chúng ta sự khoan dung, hoà nhã của tâm trí thành thục, sự tĩnh lặng của tâm hồn thanh thản, sự bình tĩnh của tinh thần hiểu biết và sự yêu thương hoà hợp, thống nhất dành cho mọi vật sống."`,
        citation: '(Theo Uyn Đu-ran, Câu chuyện văn minh, Phần 1: Di sản phương Đông của chúng ta, dẫn theo SGK Lịch sử 10, tr. 27)',
        items: [
          { key: 'a', text: 'Cả Hin-đu giáo và Phật giáo đều ra đời tại Ấn Độ, nhưng Phật giáo đã dần suy yếu và mất đi ảnh hưởng ở nơi khởi phát, trong khi Hin-đu giáo duy trì được sức sống bền bỉ và chi phối sâu sắc đời sống xã hội Ấn Độ.', answer: true },
          { key: 'b', text: 'Chữ viết cổ của Ấn Độ (như chữ Bra-hmi) được dùng để ghi chép nhiều mặt của đời sống, tư tưởng – tôn giáo và truyền bá sang Đông Nam Á để cải biên thành chữ viết bản địa.', answer: true },
          { key: 'c', text: 'Khác với văn minh Ai Cập cổ đại tập trung kiến trúc vào lăng mộ hoàng gia, nghệ thuật kiến trúc Ấn Độ thời cổ – trung đại chịu sự chi phối đa dạng của nhiều tôn giáo như Phật giáo, Hin-đu giáo và Hồi giáo.', answer: true },
          { key: 'd', text: 'Văn minh Ấn Độ thời cổ – trung đại có nhiều đóng góp nổi bật cả về kinh nghiệm thực tiễn lẫn tri thức khoa học – tư tưởng (như toán học, thiên văn học, triết học).', answer: true }
        ]
      },
      {
        type: 'tf', id: 'tf4', label: 'Phần II – Câu 4 (Đúng – Sai)',
        source: `"Thời Phục hưng (thế kỉ XIV – XVII) được gọi theo tên của phong trào Văn hoá Phục hưng – một trào lưu văn hoá ở Tây Âu trên cơ sở phục hưng những thành tựu và giá trị của nền văn minh Hy Lạp – La Mã thời cổ đại... Thành tựu của Văn hoá Phục hưng có ý nghĩa vô cùng to lớn đối với văn minh Tây Âu và nhân loại. Văn hoá Phục hưng được coi là cuộc đấu tranh công khai đầu tiên trên lĩnh vực văn hoá, tư tưởng của giai cấp tư sản chống lại chế độ phong kiến lỗi thời, mở đường cho văn minh Tây Âu phát triển trong những thế kỉ tiếp theo."`,
        citation: '(Sách giáo khoa Lịch sử 10, NXB Giáo dục Việt Nam, tr. 35, 37)',
        items: [
          { key: 'a', text: 'Văn hoá Phục hưng thực chất là phong trào sao chép nguyên vẹn toàn bộ các giá trị văn hoá, nghệ thuật của văn minh Hy Lạp – La Mã cổ đại nhằm duy trì chế độ phong kiến Tây Âu.', answer: false },
          { key: 'b', text: 'Sự bùng nổ của các thành tựu thiên văn học thời Phục hưng (với thuyết Nhật tâm của Cô-péc-ních, Bru-nô, Ga-li-lê) không chỉ là bước ngoặt của khoa học tự nhiên mà còn giáng một đòn mạnh mẽ vào thế giới quan duy tâm và sự chi phối của Thần học đương thời.', answer: true },
          { key: 'c', text: 'Trong lĩnh vực kiến trúc và nghệ thuật tạo hình, phong trào Phục hưng khởi phát từ I-ta-li-a rồi lan rộng ra khắp châu Âu, đề cao sự hài hòa, tính đối xứng, tỉ lệ hình học và vẻ đẹp chân thực của con người thay vì bị gò bó bởi giáo lí khắt khe.', answer: true },
          { key: 'd', text: 'Khác với các cuộc đấu tranh chống phong kiến trước đó chỉ diễn ra bằng bạo lực vũ trang của nông dân, Văn hoá Phục hưng là cuộc đấu tranh công khai đầu tiên của giai cấp tư sản trên mặt trận văn hoá – tư tưởng, mở đường cho sự phát triển của văn minh Tây Âu.', answer: true }
        ]
      },
      {
        type: 'tf', id: 'tf5', label: 'Phần II – Câu 5 (Đúng – Sai)',
        source: `Vào thế kỉ VIII, người Ả Rập nhờ dịch tác phẩm Sít – han – ta mà học tập được chữ số Ấn Độ. Từ Ả Rập, hệ thống chữ số này được truyền sang châu Âu, do đó những chữ số này thường bị gọi nhầm là chữ số Ả Rập. Tư liệu sớm nhất về những chữ số này là các bia đá của A – sô – ca khắc từ thế kỉ III TCN. Tuy nhiên, con số 0 được thấy sớm nhất trong một tài liệu Ả rập năm 873, sau đó 3 năm mới thấy trong tài liệu Ấn Độ. Mặc dầu vậy, người ta vẫn cho rằng, số 0 cũng do người Ấn Độ sáng tạo.`,
        citation: '(Theo Vũ Dương Ninh (Chủ biên), Lịch sử văn minh thế giới, NXB Giáo dục, Hà Nội, 1991, tr. 81)',
        items: [
          { key: 'a', text: 'Việc sáng tạo ra hệ thống chữ số tự nhiên là một thành tựu nổi bật của văn minh Ấn Độ trên lĩnh vực Toán học.', answer: true },
          { key: 'b', text: 'Hệ thống chữ số tự nhiên được cư dân Ấn Độ sáng tạo ra vào khoảng thế kỉ VIII.', answer: false },
          { key: 'c', text: 'Dựa trên các tư liệu lịch sử, hiện nay, hầu hết ý kiến đều cho rằng chữ số 0 là do người Ả Rập sáng tạo nên.', answer: false },
          { key: 'd', text: 'Chữ số tự nhiên được sáng tạo từ phương Đông, sau đó được lan truyền rộng rãi sang phương Tây.', answer: true }
        ]
      }
    ];

    // =========================================================================
    // 2. HÌNH MINH HỌA SVG
    // =========================================================================
    function getIllustrationSVG(type) {
      if (type === 'great_wall') {
        return `
          <svg viewBox="0 0 600 185" class="w-full h-auto rounded-2xl bg-gradient-to-b from-amber-100 via-orange-50 to-emerald-100/70 border border-cream-300 shadow-inner">
            <circle cx="515" cy="42" r="22" fill="#f59e0b" opacity="0.35"/>
            <circle cx="515" cy="42" r="14" fill="#fbbf24" opacity="0.8"/>
            <path d="M0 185 L0 115 L100 60 L210 120 L330 50 L450 120 L550 70 L600 100 L600 185 Z" fill="#78716c" opacity="0.25"/>
            <path d="M0 185 L0 135 L135 85 L260 140 L380 78 L505 135 L600 110 L600 185 Z" fill="#059669" opacity="0.35"/>
            <path d="M0 185 L0 155 L175 115 L325 158 L465 112 L600 145 L600 185 Z" fill="#047857" opacity="0.55"/>
            <path d="M20 165 Q140 115 240 128 T460 95 L580 125 L580 148 L460 118 T240 150 Q140 138 20 185 Z" fill="#e7e5e4" stroke="#78716c" stroke-width="2"/>
            <path d="M20 160 Q140 110 240 123 T460 90 L580 120" fill="none" stroke="#57534e" stroke-width="3.5" stroke-dasharray="10,6"/>
            <rect x="220" y="96" width="38" height="32" fill="#d6d3d1" stroke="#57534e" stroke-width="2" rx="2"/>
            <path d="M214 96 L239 80 L264 96 Z" fill="#8c3824"/>
            <rect x="234" y="106" width="10" height="12" fill="#2e2620" rx="1"/>
            <rect x="440" y="64" width="38" height="32" fill="#d6d3d1" stroke="#57534e" stroke-width="2" rx="2"/>
            <path d="M434 64 L459 48 L484 64 Z" fill="#8c3824"/>
            <rect x="454" y="74" width="10" height="12" fill="#2e2620" rx="1"/>
          </svg>
        `;
      }
      if (type === 'venus') {
        return `
          <svg viewBox="0 0 600 185" class="w-full h-auto rounded-2xl bg-gradient-to-b from-cream-100 via-cream-200 to-cream-300/70 border border-cream-300 shadow-inner">
            <path d="M220 185 L220 68 A80 55 0 0 1 380 68 L380 185 Z" fill="#FDFBF7" stroke="#E2D6C1" stroke-width="2"/>
            <rect x="255" y="155" width="90" height="30" fill="#a8a29e" stroke="#78716c" stroke-width="1.5"/>
            <rect x="248" y="149" width="104" height="8" fill="#d6d3d1" stroke="#78716c" stroke-width="1"/>
            <g transform="translate(300, 149)">
              <path d="M-21 0 Q-25 -34 -17 -56 L15 -56 Q25 -34 19 0 Z" fill="#fafaf9" stroke="#78716c" stroke-width="1.8"/>
              <path d="M-17 -50 Q0 -38 15 -46 M-19 -33 Q2 -23 17 -30 M-20 -17 Q0 -9 18 -14" fill="none" stroke="#a8a29e" stroke-width="1.4"/>
              <path d="M-14 -56 Q-16 -79 -11 -95 Q0 -99 12 -95 Q16 -79 13 -56 Z" fill="#fafaf9" stroke="#78716c" stroke-width="1.8"/>
              <ellipse cx="0" cy="-109" rx="9.5" ry="11.5" fill="#fafaf9" stroke="#78716c" stroke-width="1.8"/>
              <circle cx="8.5" cy="-113" r="4.5" fill="#e7e5e4" stroke="#78716c" stroke-width="1.2"/>
              <rect x="-3.5" y="-99" width="7" height="6" fill="#fafaf9"/>
            </g>
            <text x="120" y="98" font-family="Playfair Display, serif" font-size="14" fill="#8C3824" font-style="italic" opacity="0.75">Hy Lạp</text>
            <text x="435" y="98" font-family="Playfair Display, serif" font-size="14" fill="#8C3824" font-style="italic" opacity="0.75">cổ đại</text>
          </svg>
        `;
      }
      return '';
    }

    // =========================================================================
    // 3. TRẠNG THÁI ỨNG DỤNG
    // =========================================================================
    let queue = [];
    let currentIndex = 0;
    let userRecords = {}; // { [id]: { answered: bool, isCorrect: bool, value: any } }
    let streak = 0;
    let maxStreak = 0;

    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function showSection(id) {
      ['welcomeScreen', 'quizScreen', 'resultScreen'].forEach(s => {
        const el = document.getElementById(s);
        if (s === id) {
          el.classList.remove('hidden');
          if (s === 'quizScreen') el.classList.add('flex');
        } else {
          el.classList.add('hidden');
          if (s === 'quizScreen') el.classList.remove('flex');
        }
      });
    }

    function startQuiz() {
      const mode = document.querySelector('input[name="quizMode"]:checked').value;
      const shouldShuffle = document.getElementById('shuffleToggle').checked;

      if (mode === 'all') queue = [...mcData, ...tfData];
      else if (mode === 'mc') queue = [...mcData];
      else queue = [...tfData];

      if (shouldShuffle) queue = shuffleArray(queue);

      currentIndex = 0;
      userRecords = {};
      streak = 0;
      maxStreak = 0;
      updateStreakUI(false);

      showSection('quizScreen');
      renderCurrentQuestion();
    }

    function retryWrongQuestions() {
      const wrongList = queue.filter(q => userRecords[q.id] && !userRecords[q.id].isCorrect);
      if (wrongList.length === 0) return;

      queue = shuffleArray(wrongList);
      currentIndex = 0;
      userRecords = {};
      streak = 0;
      updateStreakUI(false);

      showSection('quizScreen');
      renderCurrentQuestion();
    }

    function returnToWelcome() {
      closeExitModal();
      showSection('welcomeScreen');
    }

    function confirmExit() {
      const modal = document.getElementById('exitModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeExitModal() {
      const modal = document.getElementById('exitModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function updateStreakUI(animate) {
      document.getElementById('streakCount').textContent = streak;
      if (animate) {
        const badge = document.getElementById('streakBadge');
        badge.classList.remove('streak-pop');
        void badge.offsetWidth;
        badge.classList.add('streak-pop');
      }
    }

    // =========================================================================
    // 4. HIỂN THỊ TỪNG CÂU HỎI (RENDER)
    // =========================================================================
    function renderCurrentQuestion() {
      const q = queue[currentIndex];
      const rec = userRecords[q.id] || { answered: false, isCorrect: false, value: q.type === 'tf' ? {} : null };

      // Update header
      document.getElementById('currentIndexLabel').textContent = currentIndex + 1;
      document.getElementById('totalQuestionsLabel').textContent = queue.length;
      document.getElementById('prevBtn').disabled = currentIndex === 0;

      const pct = Math.round(((currentIndex + (rec.answered ? 1 : 0)) / queue.length) * 100);
      document.getElementById('quizProgressBar').style.width = `${pct}%`;

      const card = document.getElementById('questionCard');
      // Retrigger enter animation
      card.classList.remove('card-enter');
      void card.offsetWidth;
      card.classList.add('card-enter');

      if (q.type === 'mc') {
        card.innerHTML = renderMCCard(q, rec);
      } else {
        card.innerHTML = renderTFCard(q, rec);
      }
    }

    function renderMCCard(q, rec) {
      const keys = ['A', 'B', 'C', 'D'];
      const nums = { A: '1', B: '2', C: '3', D: '4' };

      return `
        <div class="mb-4 flex items-center justify-between gap-2">
          <span class="px-3 py-1 rounded-full bg-cream-200 text-terracotta-700 font-bold text-xs tracking-wide border border-cream-300">
            ${q.label}
          </span>
          <span class="text-xs text-ink-700/60 hidden sm:inline">Phím tắt: 1–4 hoặc A–D</span>
        </div>

        <h2 class="font-serif text-xl sm:text-2xl font-bold text-ink-900 leading-snug mb-5">
          ${q.question}
        </h2>

        ${q.illustration ? `
          <div class="mb-6 max-w-lg mx-auto">
            ${getIllustrationSVG(q.illustration)}
            <p class="text-center text-xs text-ink-700/70 italic mt-2">${q.caption}</p>
          </div>
        ` : ''}

        <div class="space-y-3">
          ${keys.map(k => {
            const isSelected = rec.value === k;
            const isRight = q.answer === k;

            let btnStyle = 'bg-white border-cream-300 text-ink-800 hover:border-terracotta-500 hover:bg-terracotta-500/5';
            let badgeStyle = 'bg-cream-100 text-ink-700 border-cream-300';

            if (rec.answered) {
              if (isRight) {
                btnStyle = 'bg-emerald-50 border-emerald-500 text-emerald-950 font-semibold ring-1 ring-emerald-400';
                badgeStyle = 'bg-emerald-600 text-white border-emerald-600';
              } else if (isSelected && !isRight) {
                btnStyle = 'bg-rose-50 border-rose-400 text-rose-900';
                badgeStyle = 'bg-rose-600 text-white border-rose-600';
              } else {
                btnStyle = 'bg-cream-100/60 border-cream-200 text-ink-700/50';
              }
            }

            return `
              <button
                onclick="answerMC('${k}')"
                class="w-full flex items-center gap-3.5 p-4 rounded-2xl border-2 text-left transition ${btnStyle} ${rec.answered ? 'cursor-default' : 'cursor-pointer active:scale-[0.99]'}"
              >
                <span class="w-9 h-9 rounded-xl border flex items-center justify-center font-bold text-sm shrink-0 ${badgeStyle}">${k}</span>
                <span class="text-sm sm:text-base leading-snug flex-1">${q.options[k]}</span>
                <span class="hidden sm:inline-flex items-center justify-center w-6 h-6 rounded bg-cream-100 text-[10px] font-mono text-ink-700/60 border border-cream-200">${nums[k]}</span>
              </button>
            `;
          }).join('')}
        </div>

        ${rec.answered ? `
          <div class="mt-6 pt-5 border-t border-cream-300 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-2.5 text-sm font-semibold ${rec.isCorrect ? 'text-emerald-700' : 'text-rose-700'}">
              <i class="fa-solid ${rec.isCorrect ? 'fa-circle-check text-xl' : 'fa-circle-xmark text-xl'}"></i>
              <span>${rec.isCorrect ? 'Chính xác! Tiếp tục phát huy nhé.' : `Chưa đúng! Đáp án đúng là <strong>${q.answer}</strong>.`}</span>
            </div>
            <button onclick="nextQuestion()" class="w-full sm:w-auto px-6 py-3 rounded-xl bg-ink-900 hover:bg-ink-800 text-cream-50 font-bold text-sm shadow-md transition flex items-center justify-center gap-2 cursor-pointer">
              <span>${currentIndex === queue.length - 1 ? 'Xem kết quả' : 'Câu tiếp theo'}</span>
              <i class="fa-solid fa-arrow-right"></i>
            </button>
          </div>
        ` : ''}
      `;
    }

    function renderTFCard(q, rec) {
      const userMap = rec.value || {};
      const allPicked = q.items.every(it => userMap[it.key] !== undefined);

      return `
        <div class="mb-3 flex items-center justify-between gap-2">
          <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-900 font-bold text-xs tracking-wide border border-amber-300">
            ${q.label}
          </span>
        </div>

        <!-- Source Box -->
        <blockquote class="bg-cream-100 border-l-4 border-terracotta-500 rounded-r-2xl p-4 sm:p-5 mb-5 text-sm sm:text-[15px] text-ink-800 leading-relaxed shadow-inner">
          <div class="text-[11px] font-bold uppercase tracking-wider text-terracotta-700 mb-2 flex items-center gap-1.5 not-italic">
            <i class="fa-solid fa-book-open"></i> Tư liệu lịch sử
          </div>
          <div class="italic">${q.source}</div>
          ${q.citation ? `<footer class="mt-2.5 text-xs text-ink-700/80 font-medium text-right not-italic">${q.citation}</footer>` : ''}
        </blockquote>
          ${q.items.map(it => {
            const val = userMap[it.key];
            const isCorrectItem = val === it.answer;

            let rowStyle = 'bg-white border-cream-300';
            if (rec.answered) {
              rowStyle = isCorrectItem ? 'bg-emerald-50/70 border-emerald-400' : 'bg-rose-50/70 border-rose-400';
            }

            const tBtn = val === true
              ? (rec.answered && !it.answer ? 'bg-rose-600 text-white border-rose-600' : 'bg-emerald-600 text-white border-emerald-600')
              : (rec.answered && it.answer ? 'bg-emerald-100 text-emerald-800 border-emerald-500 ring-1 ring-emerald-400' : 'bg-cream-50 text-ink-700 border-cream-300 hover:bg-emerald-50');

            const fBtn = val === false
              ? (rec.answered && it.answer ? 'bg-rose-600 text-white border-rose-600' : 'bg-terracotta-600 text-white border-terracotta-600')
              : (rec.answered && !it.answer ? 'bg-emerald-100 text-emerald-800 border-emerald-500 ring-1 ring-emerald-400' : 'bg-cream-50 text-ink-700 border-cream-300 hover:bg-rose-50');

            return `
              <div class="rounded-2xl border-2 ${rowStyle} p-3.5 sm:p-4 transition">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                  <div class="text-sm text-ink-900 leading-relaxed flex-1">
                    <span class="font-bold text-terracotta-700 mr-1">${it.key})</span> ${it.text}
                  </div>
                  <div class="flex items-center gap-2 shrink-0">
                    <button onclick="pickTF('${it.key}', true)" class="px-4 py-2 rounded-xl border text-xs font-bold transition ${tBtn} ${rec.answered ? 'cursor-default' : 'cursor-pointer'}">
                      Đúng
                    </button>
                    <button onclick="pickTF('${it.key}', false)" class="px-4 py-2 rounded-xl border text-xs font-bold transition ${fBtn} ${rec.answered ? 'cursor-default' : 'cursor-pointer'}">
                      Sai
                    </button>
                  </div>
                </div>
                ${rec.answered && !isCorrectItem ? `
                  <p class="mt-2 text-xs font-bold text-rose-700">Đáp án đúng: ${it.answer ? 'Đúng' : 'Sai'}</p>
                ` : ''}
              </div>
            `;
          }).join('')}
        </div>

        <div class="mt-6 pt-5 border-t border-cream-300 flex flex-col sm:flex-row items-center justify-between gap-4">
          ${!rec.answered ? `
            <span class="text-xs text-ink-700/70">Hãy chọn đủ 4 ý để kiểm tra đáp án.</span>
            <button onclick="checkTF()" ${allPicked ? '' : 'disabled'} class="w-full sm:w-auto px-6 py-3 rounded-xl bg-terracotta-500 hover:bg-terracotta-600 disabled:bg-cream-300 disabled:text-ink-700/50 text-white font-bold text-sm shadow-md transition cursor-pointer">
              Kiểm tra đáp án
            </button>
          ` : `
            <div class="flex items-center gap-2.5 text-sm font-semibold ${rec.isCorrect ? 'text-emerald-700' : 'text-rose-700'}">
              <i class="fa-solid ${rec.isCorrect ? 'fa-circle-check text-xl' : 'fa-circle-info text-xl'}"></i>
              <span>${rec.isCorrect ? 'Hoàn hảo! Bạn đúng cả 4 ý!' : 'Một số ý chưa chính xác, xem lại đáp án ở trên nhé.'}</span>
            </div>
            <button onclick="nextQuestion()" class="w-full sm:w-auto px-6 py-3 rounded-xl bg-ink-900 hover:bg-ink-800 text-cream-50 font-bold text-sm shadow-md transition flex items-center justify-center gap-2 cursor-pointer">
              <span>${currentIndex === queue.length - 1 ? 'Xem kết quả' : 'Câu tiếp theo'}</span>
              <i class="fa-solid fa-arrow-right"></i>
            </button>
          `}
        </div>
      `;
    }

    // =========================================================================
    // 5. TƯƠNG TÁC TRẢ LỜI & CHUYỂN CÂU
    // =========================================================================
    function answerMC(key) {
      const q = queue[currentIndex];
      if (userRecords[q.id] && userRecords[q.id].answered) return;

      const isCorrect = key === q.answer;
      userRecords[q.id] = { answered: true, isCorrect, value: key };

      if (isCorrect) {
        streak++;
        if (streak > maxStreak) maxStreak = streak;
        updateStreakUI(true);
      } else {
        streak = 0;
        updateStreakUI(false);
      }
      renderCurrentQuestion();
    }

    function pickTF(itemKey, val) {
      const q = queue[currentIndex];
      if (userRecords[q.id] && userRecords[q.id].answered) return;

      if (!userRecords[q.id]) {
        userRecords[q.id] = { answered: false, isCorrect: false, value: {} };
      }
      userRecords[q.id].value[itemKey] = val;
      renderCurrentQuestion();
    }

    function checkTF() {
      const q = queue[currentIndex];
      const rec = userRecords[q.id];
      if (!rec || rec.answered) return;

      const allRight = q.items.every(it => rec.value[it.key] === it.answer);
      rec.answered = true;
      rec.isCorrect = allRight;

      if (allRight) {
        streak++;
        if (streak > maxStreak) maxStreak = streak;
        updateStreakUI(true);
      } else {
        streak = 0;
        updateStreakUI(false);
      }
      renderCurrentQuestion();
    }

    function nextQuestion() {
      if (currentIndex < queue.length - 1) {
        currentIndex++;
        renderCurrentQuestion();
      } else {
        showResults();
      }
    }

    function goBackQuestion() {
      if (currentIndex > 0) {
        currentIndex--;
        renderCurrentQuestion();
      }
    }

    // =========================================================================
    // 6. KẾT QUẢ
    // =========================================================================
    function showResults() {
      let correct = 0;
      let wrong = 0;
      queue.forEach(q => {
        if (userRecords[q.id] && userRecords[q.id].isCorrect) correct++;
        else wrong++;
      });

      const score = ((correct / queue.length) * 10).toFixed(1);
      document.getElementById('resultScore').textContent = score;
      document.getElementById('resultCorrect').textContent = correct;
      document.getElementById('resultWrong').textContent = wrong;
      document.getElementById('resultMaxStreak').textContent = maxStreak;

      const title = document.getElementById('resultTitle');
      const sub = document.getElementById('resultSubtitle');
      if (score >= 9) {
        title.textContent = 'Xuất Sắc!';
        sub.textContent = 'Bạn nắm vững toàn bộ kiến thức Lịch sử 10!';
      } else if (score >= 7) {
        title.textContent = 'Rất Tốt!';
        sub.textContent = 'Chỉ cần ôn thêm một chút nữa là đạt điểm tuyệt đối.';
      } else {
        title.textContent = 'Cố Gắng Lên!';
        sub.textContent = 'Hãy nhấn "Ôn lại câu làm sai" để ghi nhớ sâu hơn nhé.';
      }

      const retryBtn = document.getElementById('retryWrongBtn');
      if (wrong > 0) {
        retryBtn.classList.remove('hidden');
        document.getElementById('wrongCountBtn').textContent = wrong;
      } else {
        retryBtn.classList.add('hidden');
      }

      showSection('resultScreen');
    }

    // =========================================================================
    // 7. PHÍM TẮT BÀN PHÍM (KEYBOARD SHORTCUTS)
    // =========================================================================
    document.addEventListener('keydown', (e) => {
      const quizVisible = !document.getElementById('quizScreen').classList.contains('hidden');
      if (!quizVisible || queue.length === 0) return;

      const q = queue[currentIndex];
      const rec = userRecords[q.id];
      const k = e.key.toUpperCase();

      if (q.type === 'mc' && (!rec || !rec.answered)) {
        const map = { '1': 'A', '2': 'B', '3': 'C', '4': 'D', 'A': 'A', 'B': 'B', 'C': 'C', 'D': 'D' };
        if (map[k]) {
          e.preventDefault();
          answerMC(map[k]);
        }
      } else if (e.key === 'Enter' && rec && rec.answered) {
        e.preventDefault();
        nextQuestion();
      }
    });
  </script>
</body>
</html>

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kho Mod Minecraft Bedrock</title>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #0b0f19;
            --card-bg: rgba(22, 27, 34, 0.7);
            --card-border: rgba(255, 255, 255, 0.08);
            --text-primary: #f0f6fc;
            --text-secondary: #8b949e;
            --accent-color: #f7931a;
            --accent-glow: rgba(247, 147, 26, 0.25);
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Outfit', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-primary);
            min-height: 100vh;
            background-image: 
                radial-gradient(at 10% 20%, rgba(247, 147, 26, 0.05) 0px, transparent 50%),
                radial-gradient(at 90% 80%, rgba(30, 144, 255, 0.05) 0px, transparent 50%);
            padding-bottom: 50px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Header Style */
        header {
            text-align: center;
            padding: 50px 20px 30px;
        }

        header h1 {
            font-size: 2.8rem;
            font-weight: 700;
            background: linear-gradient(135deg, #fff 30%, var(--accent-color) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
            letter-spacing: -0.5px;
        }

        header p {
            color: var(--text-secondary);
            font-size: 1.05rem;
            max-width: 550px;
            margin: 0 auto;
        }

        /* Search & Filter Bar */
        .filter-section {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin: 30px 0;
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            padding: 20px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
        }

        .search-box input {
            width: 100%;
            padding: 14px 20px;
            background: rgba(0, 0, 0, 0.3);
            border: 1px solid var(--card-border);
            border-radius: 12px;
            color: var(--text-primary);
            font-size: 1rem;
            outline: none;
            transition: var(--transition);
            font-family: 'Outfit', sans-serif;
        }

        .search-box input:focus {
            border-color: var(--accent-color);
            box-shadow: 0 0 15px var(--accent-glow);
        }

        .categories {
            display: flex;
            gap: 10px;
            overflow-x: auto;
            padding-bottom: 5px;
        }

        .category-btn {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid var(--card-border);
            color: var(--text-secondary);
            padding: 8px 18px;
            border-radius: 30px;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: 500;
            transition: var(--transition);
            white-space: nowrap;
            font-family: 'Outfit', sans-serif;
        }

        .category-btn:hover, .category-btn.active {
            background: var(--accent-color);
            color: #000;
            border-color: var(--accent-color);
            font-weight: 600;
            box-shadow: 0 4px 12px var(--accent-glow);
        }

        /* Grid Layout */
        .section-title {
            font-size: 1.3rem;
            font-weight: 600;
            margin: 40px 0 20px;
            display: flex;
            align-items: center;
            gap: 10px;
            color: var(--text-primary);
        }

        .mod-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
        }

        /* Mod Card Style */
        .mod-card {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 20px;
            padding: 24px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: var(--transition);
            backdrop-filter: blur(10px);
            position: relative;
            overflow: hidden;
        }

        .mod-card:hover {
            transform: translateY(-5px);
            border-color: rgba(247, 147, 26, 0.4);
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.4);
        }

        .mod-badge {
            align-self: flex-start;
            background: rgba(247, 147, 26, 0.1);
            color: var(--accent-color);
            padding: 4px 10px;
            font-size: 0.75rem;
            font-weight: 600;
            border-radius: 6px;
            text-transform: uppercase;
            margin-bottom: 15px;
            letter-spacing: 0.5px;
        }

        .mod-info h3 {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 8px;
            color: var(--text-primary);
        }

        .mod-info p {
            font-size: 0.9rem;
            color: var(--text-secondary);
            line-height: 1.5;
            margin-bottom: 20px;
        }

        .download-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--card-border);
            color: var(--text-primary);
            padding: 12px;
            border-radius: 12px;
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 600;
            transition: var(--transition);
        }

        .download-btn:hover {
            background: var(--accent-color);
            color: #000;
            border-color: var(--accent-color);
            box-shadow: 0 4px 15px var(--accent-glow);
        }

        /* Guide Box */
        .guide-box {
            margin-top: 50px;
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 20px;
            padding: 30px;
            backdrop-filter: blur(10px);
        }

        .guide-box h3 {
            color: var(--accent-color);
            font-size: 1.3rem;
            margin-bottom: 15px;
            font-weight: 600;
        }

        .guide-steps {
            display: flex;
            flex-direction: column;
            gap: 12px;
            color: var(--text-secondary);
            font-size: 0.95rem;
        }

        .guide-steps div {
            display: flex;
            gap: 10px;
            align-items: flex-start;
        }

        .guide-steps span {
            background: rgba(247, 147, 26, 0.1);
            color: var(--accent-color);
            width: 24px;
            height: 24px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
            font-weight: bold;
            flex-shrink: 0;
        }

        /* Footer */
        footer {
            text-align: center;
            margin-top: 40px;
            color: var(--text-secondary);
            font-size: 0.85rem;
        }

        /* Hidden class for search filter */
        .mod-card.hidden {
            display: none;
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>MINECRAFT BEDROCK HUB</h1>
            <p>Tuyển tập Add-on, Behavior Pack và Shader tối ưu mượt mà cho điện thoại</p>
        </header>

        <!-- Thanh tìm kiếm và lọc -->
        <div class="filter-section">
            <div class="search-box">
                <input type="text" id="searchInput" placeholder="🔍 Tìm kiếm mod, shader nhanh chóng..." onkeyup="filterMods()">
            </div>
            <div class="categories">
                <button class="category-btn active" onclick="filterCategory('all', this)">Tất cả</button>
                <button class="category-btn" onclick="filterCategory('addon', this)">📦 Add-on</button>
                <button class="category-btn" onclick="filterCategory('shader', this)">🌅 Shader</button>
            </div>
        </div>

        <!-- DANH SÁCH MOD -->
        <div id="modList">
            <h2 class="section-title">✨ Danh Sách Nổi Bật</h2>
            <div class="mod-grid">
                
                <!-- Mod 1 -->
                <div class="mod-card" data-category="addon" data-name="furnicraft 3d addon nội thất">
                    <div>
                        <span class="mod-badge">Add-on</span>
                        <div class="mod-info">
                            <h3>Furnicraft 3D Addon</h3>
                            <p>Bổ sung hơn 100+ món đồ nội thất 3D chi tiết để trang trí nhà cửa, sinh tồn cực chill.</p>
                        </div>
                    </div>
                    <!-- Thay link dấu # thành link file của bạn -->
                    <a href="#" class="download-btn" target="_blank">📥 Tải xuống (.mcpack)</a>
                </div>

                <!-- Mod 2 -->
                <div class="mod-card" data-category="addon" data-name="dynamic lighting ánh sáng đuốc">
                    <div>
                        <span class="mod-badge">Add-on</span>
                        <div class="mod-info">
                            <h3>Dynamic Lighting</h3>
                            <p>Cầm đuốc hoặc vật phẩm phát sáng trên tay sẽ tự động soi sáng không gian xung quanh.</p>
                        </div>
                    </div>
                    <a href="#" class="download-btn" target="_blank">📥 Tải xuống (.mcpack)</a>
                </div>

                <!-- Mod 3 -->
                <div class="mod-card" data-category="addon" data-name="actions stuff hoạt ảnh cử động java">
                    <div>
                        <span class="mod-badge">Add-on</span>
                        <div class="mod-info">
                            <h3>Actions & Stuff</h3>
                            <p>Đổi hoạt ảnh chuyển động của nhân vật và quái vật mượt mà, uyển chuyển chuẩn bản Java.</p>
                        </div>
                    </div>
                    <a href="#" class="download-btn" target="_blank">📥 Tải xuống (.mcpack)</a>
                </div>

                <!-- Shader 1 -->
                <div class="mod-card" data-category="shader" data-name="new render shader đồ họa nước mây">
                    <div>
                        <span class="mod-badge">Shader</span>
                        <div class="mod-info">
                            <h3>New Render Shader</h3>
                            <p>Tối ưu hóa cực tốt cho mobile, mang lại mặt nước trong vắt và mây bay chân thực.</p>
                        </div>
                    </div>
                    <a href="#" class="download-btn" target="_blank">📥 Tải xuống (.mcpack)</a>
                </div>

                <!-- Shader 2 -->
                <div class="mod-card" data-category="shader" data-name="esbe 3g shader hoàng hôn">
                    <div>
                        <span class="mod-badge">Shader</span>
                        <div class="mod-info">
                            <h3>ESBE 3G Shader</h3>
                            <p>Shader huyền thoại với ánh sáng hoàng hôn ấm áp và màu sắc rực rỡ ảo diệu.</p>
                        </div>
                    </div>
                    <a href="#" class="download-btn" target="_blank">📥 Tải xuống (.mcpack)</a>
                </div>

                <!-- Shader 3 -->
                <div class="mod-card" data-category="shader" data-name="yssbe shader đồ họa cao cấp">
                    <div>
                        <span class="mod-badge">Shader</span>
                        <div class="mod-info">
                            <h3>YSSBE Shader</h3>
                            <p>Đồ họa đỉnh cao với hiệu ứng bóng đổ sắc nét và phản chiếu ánh sáng cực chân thực.</p>
                        </div>
                    </div>
                    <a href="#" class="download-btn" target="_blank">📥 Tải xuống (.mcpack)</a>
                </div>

            </div>
        </div>

        <!-- Hướng dẫn cài đặt -->
        <div class="guide-box">
            <h3>💡 Hướng dẫn cài đặt nhanh trên điện thoại:</h3>
            <div class="guide-steps">
                <div><span>1</span> Tải file có đuôi <b>.mcpack</b> hoặc <b>.mcworld</b> về máy.</div>
                <div><span>2</span> Nhấn trực tiếp vào file vừa tải, chọn mở bằng ứng dụng <b>Minecraft</b>.</div>
                <div><span>3</span> Game tự động nhập file. Vào cài đặt thế giới (World Settings) bật gói tài nguyên lên là chiến!</div>
            </div>
        </div>

        <footer>
            <p>&copy; 2026 Kho Mod Minecraft Bedrock. Thiết kế hiện đại.</p>
        </footer>
    </div>

    <!-- Script cho thanh tìm kiếm và bộ lọc -->
    <script>
        function filterMods() {
            let input = document.getElementById('searchInput').value.toLowerCase();
            let cards = document.getElementsByClassName('mod-card');

            for (let i = 0; i < cards.length; i++) {
                let name = cards[i].getAttribute('data-name');
                if (name.includes(input)) {
                    cards[i].classList.remove('hidden');
                } else {
                    cards[i].classList.add('hidden');
                }
            }
        }

        function filterCategory(category, btn) {
            // Đổi active button
            let buttons = document.getElementsByClassName('category-btn');
            for (let b of buttons) {
                b.classList.remove('active');
            }
            btn.classList.add('active');

            // Lọc card
            let cards = document.getElementsByClassName('mod-card');
            for (let card of cards) {
                let cardCategory = card.getAttribute('data-category');
                if (category === 'all' || cardCategory === category) {
                    card.classList.remove('hidden');
                } else {
                    card.classList.add('hidden');
                }
            }
        }
    </script>
</body>
</html>

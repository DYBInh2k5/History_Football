# Football History Website - SPEC.md

## 1. Concept & Vision

Một website lịch sử bóng đá toàn diện với giao diện hiện đại, mang đậm không khí sân cỏ và cảm giác hoài cổ của bóng đá. Người dùng có thể khám phá lịch sử các giải đấu huyền thoại, các đội bóng vĩ đại và những cầu thủ nổi tiếng nhất lịch sử.

## 2. Design Language

### Aesthetic Direction
- Dark theme với accent màu xanh lá sân cỏ và vàng kim loại của cup
- Typography mạnh mẽ, thể thao
- Card-based layout với hiệu ứng hover ấn tượng
- Background gradient tối mang lại cảm giác chuyên nghiệp

### Color Palette
- Primary: #1a472a (Dark Green - sân cỏ)
- Secondary: #2d5a3d (Lighter Green)
- Accent: #d4af37 (Gold - Cup)
- Background: #0d1117 (Dark)
- Surface: #161b22 (Card background)
- Text Primary: #ffffff
- Text Secondary: #8b949e

### Typography
- Headings: 'Oswald', sans-serif (Bold, impactful)
- Body: 'Roboto', sans-serif (Clean, readable)

### Motion Philosophy
- Smooth hover transitions (0.3s ease)
- Card lift on hover với shadow
- Fade-in animations khi scroll
- Scale effect on interactive elements

## 3. Layout & Structure

### Navigation
- Fixed top navbar với logo và menu
- Sections: Trang chủ, Giải đấu, Đội bóng, Cầu thủ, Timeline

### Hero Section
- Full-width banner với hình ảnh sân bóng
- Tiêu đề ấn tượng
- Search bar để tìm kiếm

### Main Content Sections
1. **Giải đấu** - Grid 3 cột các giải đấu nổi tiếng
2. **Đội bóng** - Cards hiển thị logo và thông tin đội
3. **Cầu thủ** - Player cards với hình ảnh và stats

### Footer
- Links hữu ích
- Social media icons

## 4. Features & Interactions

### Core Features
- **Navigation**: Smooth scroll đến các section
- **Search**: Filter nội dung theo từ khóa
- **Tab switching**: Chuyển đổi giữa các category
- **Card hover**: Hiệu ứng lift với shadow
- **Image Gallery**: Hiển thị các khoảnh khắc lịch sử với hình ảnh thực tế
- **Stadiums Showcase**: Giới thiệu các đấu trường huyền thoại
- **Football Quiz**: Trò chơi trắc nghiệm kiến thức lịch sử bóng đá
- **Scroll Reveal**: Hiệu ứng các phần tử xuất hiện mượt mà khi cuộn trang

### Data Sections (Expanded)
1. **Giải đấu**: Premier League, La Liga, Serie A, Bundesliga, Ligue 1, Champions League, World Cup, Euro, Copa America.
2. **Đội bóng**: Manchester United, Real Madrid, Barcelona, Bayern Munich, Juventus, Liverpool, AC Milan, Ajax, Santos, Inter Milan.
3. **Cầu thủ**: Messi, Ronaldo, Pelé, Maradona, Zidane, Beckham, Cruyff, Ronaldinho, Eusebio, Roberto Baggio, Franz Beckenbauer.
4. **Khoảnh khắc lịch sử**: Bàn tay của Chúa, Cú húc đầu của Zidane, Bàn thắng thế kỷ, Cú volley của Zidane (2002), Brazil vô địch 1970, Agueroooo (2012).
5. **Sân vận động**: Wembley, Maracanã, Camp Nou, Santiago Bernabéu, San Siro, Old Trafford.
6. **Timeline**: 1863 (FA), 1930 (WC đầu tiên), 1954 (Phép màu Bern), 1956 (Ballon d'Or), 1966 (Anh vô địch), 1970 (Brazil 1970), 1992 (Champions League), 2022 (Messi vô địch).

## 5. Component Inventory (Updated)
### Stadium Card
- Large landscape image
- Capacity & Opening year
- Architectural highlight or historical significance

### Interactive Quiz Component
- Question display
- Multiple choice options
- Correct/Incorrect feedback
- Score tracking

### Reveal Animation
- `fade-in-up` class
- Delay per item in grid
- Smooth transition (0.8s)

### Navigation Bar
- Logo + Brand name
- Menu items với hover underline
- Mobile hamburger menu

### Hero Banner
- Background image overlay
- Large heading
- Subtitle text
- Search input

### Content Card
- Image container
- Title
- Description
- Hover: translateY(-5px), enhanced shadow

### Stats Badge
- Icon + Number + Label
- Compact display

### Footer
- Multi-column layout
- Copyright text

## 6. Technical Approach

- **Framework**: Vanilla HTML5, CSS3, JavaScript
- **Single Page**: Tất cả trong một file index.html
- **Embedded CSS/JS**: Không cần external files
- **Responsive**: CSS Grid + Flexbox
- **No external dependencies**: Self-contained

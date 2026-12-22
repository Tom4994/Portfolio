---
name: framer-portfolio
description: Chỉnh, đồng bộ và kiểm tra portfolio Quang Anh tại quanganh.framer.website. Dùng khi cập nhật Framer, intro, navbar kính, reel và carousel My Work trên Home, lưới All Projects, showcase toàn màn hình, case study Figma, hành trình người dùng, Graphic Design, Poster TV, sách Lumani, About, CV, Contact, responsive, publish hoặc bàn giao cho tài khoản khác.
---

# Portfolio Quang Anh trên Framer

Trao đổi ngắn gọn bằng tiếng Việt, xưng mình–bạn. Giữ nội dung website bằng tiếng Anh trừ khi được yêu cầu khác. Ưu tiên yêu cầu mới nhất và khu vực được khoanh. Khi chỉ được yêu cầu đọc web và cập nhật hướng dẫn, giữ nguyên website.

## Bắt đầu từ phiên bản đang chạy

1. Mở [Home](https://quanganh.framer.website/) và đi từ giao diện thật đến trang cần sửa. Chờ intro kết thúc hoặc dùng **Skip intro**. Quan sát cả trước và sau khi cuộn. Kiểm tra nội dung, liên kết, chữ, ảnh và trạng thái tương tác. Phân biệt site công khai, Preview, Canvas và bản nháp lưu riêng.
2. Dùng mốc đối chiếu ngày **22/12/2026** bên dưới. Mốc desktop là 1363 × 936. Xem thêm kích thước Preview đã thử trong phần showcase. Số lượng giúp phát hiện thiếu nội dung sau khi sửa. Khi có dự án mới, kiểm đếm lại. Không cố định số lượng vào code.
3. Nếu chỉnh Framer, xác nhận đúng dự án, component và props theo từng breakpoint. Sao lưu mã hiện hành cùng import liên quan. Đọc lại ngay trước khi ghi, chỉ sửa vùng có liên quan. Kiểm tra CSS ghi đè, khung cha, sticky, overflow, khả năng cuộn, tài nguyên và code sau khi Framer tự định dạng.
4. Nếu chỉ có bản chuyển tài khoản, đăng nhập bằng tài khoản được cấp quyền. Đừng xem file TSX cũ hoặc demo độc lập là bản sao của site. Khi thiếu mã, xác định đúng file trong editor trước khi thay.

| Khu vực | Vị trí cần đối chiếu |
| --- | --- |
| Điều hướng, bìa, lưới | Tìm `GlassNav.tsx`, `renderWorkCover`, `.aqMount`, `.aqGlass`, `.mWall`, `.mCard` |
| Home | Tìm `TomAmellHome.tsx`, `#lpTitle`, `#qa-work`, `#qa-about`, `#qa-contact`, `.lpWide` |
| Trang con, case và Graphic | Tìm `Portfolio.tsx`, props của page, `.reader.qDetails`, `.qaFilm`, `.qaLongform`, `.qaJourney`, `.gdMark`, `.currentReel`, `.gdCRT`, `.qaPrintShelf` |
| CV | Tìm `.qa-print3d.qaTerminal`, **Print my CV**, **Print CV preview from computer** |

Các tên file là đầu mối từ dự án. Xác nhận lại trong editor nếu có đổi tên. Khi Framer tạo nhiều biến thể DOM, chỉ đo phần tử đang hiển thị và có kích thước thực.

## Ngôn ngữ hình ảnh và điều hướng

- Dùng **Manrope** cho chữ chính và **Dancing Script** cho chữ nhấn ở Home, Work, About, CV và Contact. Kiểm tra font thực tế ở cả con của heading. Lớp `.serif` trên Home đang hiển thị Dancing Script. Tránh áp Fraunces hoặc Georgia lên toàn bộ site. Xử lý chữ vẽ riêng ở Graphic trong phạm vi banner đó.
- Giữ bầu trời xanh lam chuyển sắc, mây ấm, điểm sao sáng và các góc khung của Home. Dùng nền biển sâu cho Graphic. Ở Contact, đặt chữ trắng trực tiếp trên nền trời và biển lúc hoàng hôn. Giữ họa tiết thư hàng không trên máy bay giấy và nút điều hướng. Tham khảo màu chữ trắng, kem nhạt, xanh phấn, xanh mực `#0B2450` và xanh nhấn `#1556BC`. Lấy mẫu theo vùng trước khi sửa.
- Giữ wordmark **quang.anh** bên trái về Home. Đặt **Work · About · CV** ở giữa trong ba nút kính. Giữ **Let’s talk** bên phải dưới dạng tem thư màu kem có máy bay giấy. Trên desktop đã thấy thanh cao 44 px, cách trên 14 px. Nút hiện tại có nền sáng và `aria-current="page"`. Work cũng sáng khi đang ở Graphic. Đừng đổi wordmark thành QA. vì thấy ký hiệu đó trên vật phẩm minh họa.
- Giữ thanh điều hướng dễ đọc khi cuộn trên nền sáng và tối. Tránh cộng đôi chiều cao `.aqMount` và padding trang. Đo phần hiển thị, vùng an toàn và vị trí neo trước khi điều chỉnh. Mốc tham khảo cho lề nội dung là `clamp(20px,5.1cqw,130px)`. Trên desktop, vùng My Work rộng 1200 px, mỗi thẻ cuối Work rộng khoảng 591 px. Kiểm tra container gần nhất khi dùng cqw.
- Giữ tương phản, thao tác bàn phím, focus rõ, vùng bấm chính ít nhất 44 px và chế độ giảm chuyển động. Tránh thêm mũi tên trang trí. Bảo toàn nút trước/sau, liên kết và chỉ báo đang phục vụ thao tác. Không lặp nguyên navbar ở cuối trang.

## Home và Work là hai bố cục khác nhau

**[Home](https://quanganh.framer.website/)**

- Giữ intro có tiến trình, nút bỏ qua và trạng thái hiện nội dung sau intro. Hero **Design beyond ordinary.** có vế Design bằng chữ viết tay. Nút **Pause project reel** và **Play project reel** điều khiển reel. **View my work** nhảy đến `#qa-work`.
- **My Work.** là carousel kéo ngang có bộ đếm, tên, Previous project, Next project và nút chọn từng dự án. Chỉ một phần thẻ được dựng đồng thời. Đếm theo nút chọn hoặc dữ liệu.
- Thứ tự chín mục tại mốc kiểm tra là Sales Dashboard, dB Meter, Invoice Maker, Weather Forecast, Deep Sleep, Emoji Battery, ADHD Focus, Sober, AI Song. Chọn Weather Forecast phải hiện 04 / 09 rồi mở đúng case. Không đồng nhất thứ tự hai mục cuối với Work.
- Đặt banner Graphic Design riêng dưới carousel. Một lần bấm mở thẳng `/projects/graphic-design`. **All projects** dẫn tới `/projects`. Bảo toàn `#qa-about`, chân dung, Explore my story và cảnh liên hệ toàn màn hình `#qa-contact`.

**[Work](https://quanganh.framer.website/projects)**

- Đầu trang ghi **All Projects.**. Lưới có 22 thẻ gồm 18 dự án mở trình đọc, ba case riêng và một thẻ Graphic cuối. Hai cột ở desktop. Mỗi thẻ có hai nhãn sáng chữ tối, tên trắng góc trái dưới và gradient đủ đọc ngay khi không hover. Đồng bộ dữ liệu ảnh bìa với Home.
- Tại mốc kiểm tra, hàng đầu gồm Sales Dashboard và dB Meter. Sau Invoice Maker, Weather Forecast, Deep Sleep, Emoji Battery và ADHD Focus là AI Song rồi Sober. Tiếp theo là Home AI, Frequency, Lullaby, Bullboard, AR Drawing, Teleprompter, AI Email Assistant, LG Remote, Tattoo AI, ASVAB, AI Calorie Tracker, Subscription Manager, Graphic Design.
- Tại mốc 22/12/2026, hai thẻ cuối Subscription Manager và Graphic Design nằm cùng hàng, cùng chiều cao. Giữ khung `.mArt.qaPlansCover` để ảnh điện thoại nằm trong viền và cùng lớp chuyển màu với các thẻ khác. Tránh đặt thẻ áp chót chiếm cả hàng. Preview 1200 px cho hai thẻ 519 × 394 px, 820 px cho 351 × 267 px. Ở 390 px, hai thẻ xếp dọc, mỗi thẻ 335 × 255 px. Giữ banner Graphic toàn chiều ngang riêng ở Home.

## Showcase ưu tiên hình ảnh

- Mở [Teleprompter](https://quanganh.framer.website/projects?view=teleprompter) từ Work và từ liên kết trực tiếp. Mở thẳng vào hình hoặc cảnh tương tác phù hợp với từng app, phủ hết chiều rộng. Chỉ giữ **Back** nổi, vùng bấm ít nhất 44 px. Bỏ thanh Work / tên bài / Next project, cột Case Study, mục lục, tiêu đề lặp và nút zoom riêng. Áp dụng cho trang chi tiết, giữ nguyên điều hướng Home và lưới Work.
- Dùng frame UI nguyên vẹn từ Figma. Khi xuất, chỉ căn chỉnh bản sao, tắt quảng cáo, bỏ góc nghiêng và khung máy có sẵn. Trong `Portfolio.tsx`, `screenFrames` lưu 6 màn AI Calorie Tracker và 4 màn Emoji Battery. `sceneScreens` chọn ảnh cho cảnh mở đầu. `UScreen` giữ tỉ lệ thật cho cả Explore và phần phóng to. Không cắt UI từ bảng trình bày hoặc chồng hai khung máy. Giữ nút Enlarge dưới ảnh. Kiểm tra thanh trạng thái, nút chụp, thanh điều hướng, focus bàn phím, ảnh Next payment cao 922 px và nút đóng ở 390, 820 và 1200 px.
- Trong `Portfolio.tsx`, tìm `PortfolioStudy`, `VisualCase`, `ArtPanel`, `CaseJourney` và `ReturnMark`. Đặt Back ở góc trên trái trên desktop cho trình xem chung. Dời xuống góc dưới trái ở màn rộng tối đa 1020 px và trên cả ba trang riêng để tránh logo. Kiểm tra mỗi bìa và vùng an toàn khi cuộn.
- Giữ [Weather](https://quanganh.framer.website/projects?view=weather) và [Sales Dashboard](https://quanganh.framer.website/projects?view=course-dashboard) theo luồng cũ, gồm **Explore the screens**, Back hai cấp và phóng ảnh. Những app khác mở **Explore** ngay trong bài. Thử chọn từng trạng thái, Next, Previous, phóng ảnh, đóng bằng Escape và trả focus đúng nút. Back từ bài về Work.
- Mốc 22/12/2026 có 21 dự án UI/UX. Có 19 dự án dùng Explore với 20 phần, tổng cộng 101 màn hình vì Invoice Maker có hai phiên bản. Không đổi thumbnail cũ hoặc thêm mục vào carousel Home chỉ để cân lưới.

## Viết case study và dựng trong Figma

1. Đọc các trạng thái UI thật trước khi viết. Chọn một tình huống, mục tiêu và điểm vướng cụ thể. Gắn từng bước với một quyết định UI. Cho người xem tự mở màn phụ, trạng thái trống, lỗi và cách khôi phục khi có thiết kế tương ứng. Kết thúc bằng cách nhận biết tác vụ đã xong. Tránh sáng tác tính năng, lời phỏng vấn, số liệu hay kết quả thử nghiệm.
2. Ví dụ Teleprompter kể việc phát hiện sai một câu sát giờ quay. Người dẫn tìm thẻ kịch bản đã lưu, sửa câu trong ngữ cảnh rồi nhìn lại camera. Dòng chữ tương phản cao nằm giữa chỉ báo ghi hình và dãy điều khiển. Phần **What to test** hỏi liệu người dẫn có nhận ra máy đang ghi mà vẫn giữ được vị trí đọc. Đây là câu hỏi để kiểm chứng.
3. Trong file tổng hợp, đối chiếu 19 khung gồm cả hai bản Invoice Maker. Đối chiếu khung Journey có nhóm Explore và nhãn thời gian minh họa. Giữ nguyên Weather và Dashboard. Các chương đồ họa trong Figma là khung biên tập tĩnh. Kiểm tra chuyển động và các trạng thái bổ sung trong Framer. Với ba file riêng, tìm chương đã thêm trước khi cập nhật để tránh lặp. Giữ chữ sửa được, Auto Layout, màu và font từng app. Dùng ảnh gốc, đổi nhịp giữa toàn cảnh và cận cảnh. Kiểm tra tràn chữ, màn hình bị cắt, quảng cáo, lớp ẩn và khoảng cách giữa các khung.
4. Giữ nhịp riêng cho từng app trong `bookOrder`, `shotList`, `UserScene`, `UIExplore`, `UIStudio` và `BookChapters`. Ghép UI thực với mô tả từng trạng thái trong `uDescriptions`, kiểm tra số nhãn và thứ tự ảnh. Dùng `useCaseScroll` trên vùng cuộn thực, giữ chế độ giảm chuyển động. Khi sửa bố cục, so sánh [AI Song](https://quanganh.framer.website/projects?view=ai-song), [Home AI](https://quanganh.framer.website/projects?view=home-ai), [Lullaby](https://quanganh.framer.website/projects?view=lullaby) và [Subscription](https://quanganh.framer.website/projects?view=sub). Lullaby mở bằng màn chọn nhạc minh họa. Subscription có chín màn, gồm nhập trùng, tắt thông báo và hoàn tác thanh toán.
5. Ghi rõ **Illustrative timeline** cho lịch minh họa. **Pre-release · feedback scenario** là tình huống để kiểm chứng. Không biến mốc dự kiến, câu hỏi thử nghiệm hay ví dụ thành dữ liệu nghiên cứu hoặc nhận xét có thật. Bấm icon và điều khiển phân đoạn để đối chiếu các biến thể với UI. Không đưa bộ tiêu chuẩn nội bộ vào bài.
6. Ảnh dùng trên web nằm ở `showcases/ui/<slug>/<index>.webp` trong Tom4994/Portfolio. Phiên bản ảnh được ghim theo commit `7d57793a19870785eb8f81524469d823161d9f48`. Phạm vi cho phép đăng ảnh đợt này chỉ gồm ảnh UI đã chọn. Đối chiếu quyền và nội dung riêng tư trước mỗi lần mở rộng. Không dùng URL Figma tạm thời. Khi thêm ảnh, kiểm tra đúng đường dẫn, số thứ tự, vùng cắt và ảnh trên site public.

## Ba case riêng

Dùng `ProjectPlates` bên trong `.qaLongform`. Mở thẳng ảnh đầu tiên, không chừa khoảng trắng cho navbar. Giữ Back về Work, khả năng phóng từng bảng, Explore trực tiếp, user story và khối component, demo ở `#try-it` và liên kết cuối bài.

| Trang | Mốc nội dung | Tương tác và đích tiếp theo |
| --- | --- | --- |
| [Deep Sleep](https://quanganh.framer.website/projects/deep-sleep) | 14 bảng ảnh và Two moments, one night | Bộ trộn âm thanh, điều khiển Play, sau đó Emoji Battery |
| [Emoji Battery](https://quanganh.framer.website/projects/emoji-battery) | 8 bảng ảnh và The last step is a trust decision | Battery level, chọn Lemon, Mint hoặc Berry, sau đó Sober |
| [Sober](https://quanganh.framer.website/projects/sober) | 15 bảng ảnh và When a streak is not enough | Check-in từ Tough đến Great, sau đó Graphic Design |

## Graphic Design

Mở [Graphic Design](https://quanganh.framer.website/projects/graphic-design) từ Home và Work bằng một lần bấm. Giữ ALL PROJECTS trở về Work. Giữ banner dưới nước, tiêu đề có tên truy cập Graphic Design, cá mập dẫn tới Sixnature, các ảnh nổi có hành động và Dive into the work. Khi sửa chữ GRAPHIC, kiểm tra từng lớp chữ, hiệu ứng và vùng bấm. Tránh đổi font toàn site. Giữ **Showcase Reel** ở `#showcase` cùng Pause và các ảnh mở được.

| Chương | Điểm nhận dạng | Cần giữ |
| --- | --- | --- |
| 01 Campaigns | `#art-2` · Poster Design | Mai Anh Fruits, DeLaSol, Bếp VIP, đổi nhóm và mở poster |
| 02 Identity | `#art-1` · Identity Design | 10 bộ, mỗi logo có 4 mockup. Nổi bật Sixnature và Bici Sport, tiếp theo là 8 bộ khác |
| 03 Books | `#art-0` · Book Design | Lumani, bìa xanh, mục lục, lật trang, View pages và Close book |
| 04 Print | `#art-3` · Print Design | TOMOSIA, Sixnature booklet, Hotel flyer, Phát Linh Hotel và Bếp VIP cùng lưới, không chia tab |
| 05 Index | `#art-4` · All Work | 9 dự án trong cùng một lưới, bỏ thanh lọc và bộ đếm tổng. |
| 06 Contact | [Get in touch](https://quanganh.framer.website/projects/graphic-design#graphic-contact) · Let’s Talk | Giữ chữ chuyển sắc, nét viết tay, chai thư dưới nước và nút Back to top. |

- Ở chân trang Graphic Design, giữ `SeaContact` tách biệt với `#qa-contact` của Home. Cả chai thư và địa chỉ mở cùng một mailto lấy từ props. Thử Copy email bằng chuột và bàn phím, dán ra để đối chiếu. Khi giảm chuyển động, hiện ngay toàn bộ chữ và dừng hiệu ứng. Trên điện thoại, đặt chai giữa tiêu đề và nút email. Kiểm tra địa chỉ vừa một dòng ở khung 320 px.

- **Poster TV** dùng Select cho ảnh bên cạnh và Open cho ảnh giữa. Thử Select Cherry pink, Open Cherry pink, kiểm tra `?view=mai-anh`, bấm phím phải tới Apple story và Escape trở về Graphic. Trong trình xem tác phẩm, mở hình lớn vừa khung. Giữ Back, phóng bằng cách nhấn vào ảnh, chuyển ảnh bằng nút hai bên hoặc vuốt. Bỏ thanh tiêu đề và cột mô tả. Không dò nút chỉ bằng nội dung chữ vẽ trên khung TV.
- Lấy tỉ lệ gốc mỗi ảnh, giới hạn theo chiều rộng và chiều cao. Tránh cắt poster ngang, dọc và vuông. Giữ tâm ổn định khi đổi ảnh. Kiểm tra kéo, vuốt, cuộn dọc, chuyển vòng, bàn phím và giảm chuyển động trên đúng thành phần có hỗ trợ.
- **Lumani** có mục The agency, Partners, Rosamia, Hospitality, Food & beverage và Nightlife. Giữ bìa xanh, ánh nước, nút mở, lật trang và ảnh gốc trong sách.
- **TOMOSIA** chỉ dùng bìa và hai trang về nghề nghiệp, giá trị của công ty trong mockup tự lật ở Print. Bấm để chạy lại, giảm chuyển động thì xem từng ảnh. Không xuất hồ sơ đầy đủ, thông tin khách hàng, trang chưa duyệt hoặc đường dẫn nguồn. Không thêm lại mục Profile trùng lặp.
- **All Work** mở đúng ảnh con vừa bấm. Thử bộ đồ tennis ở `?view=bici-sport&photo=4` rồi Back về đúng vị trí. Kiểm tra Lumani cuối lưới. Identity gồm Sixnature, Bici Sport và DeLaSol. Social gồm Phát Linh Hotel, Bếp VIP và Mai Anh Fruits. Print gồm Sixnature booklet, Hotel flyer và Lumani Agency. Brochure khách sạn thuộc Phát Linh, trang đôi đồ bếp thuộc Bếp VIP. Kiểm tra nội dung trên ảnh khi thay đổi thứ tự.
- `GraphicPlates.tsx` giữ ảnh và logo gốc. `LogoOne.tsx`, `LogoTwo.tsx` và `LogoThree.tsx` cung cấp 40 mockup minh họa cho `markProjects` trong `Portfolio.tsx`. Mỗi logo có 4 ứng dụng. Chỉ dùng AI để tạo hoặc làm sạch nền vật phẩm trống. Đặt trực tiếp SVG gốc từ Figma lên nền. Giữ nguyên đường nét, tỉ lệ, chữ phụ và mọi chi tiết của logo. Không dùng AI vẽ lại hoặc gõ lại chữ. Chỉnh màu mực và bóng ở lớp ngoài. Kiểm tra SVG nhúng trùng bản gốc rồi xuất WebP cho web. Giữ các bản vector tách lớp trong kho riêng. Không đưa tệp nguồn hoặc tài liệu riêng lên repo công khai.
- `BrandRoom` và `GalleryShot` mở thẳng ảnh đang hiển thị. `logo-sixnature` và `logo-bici-sport` có đường dẫn riêng để giữ nguyên dự án gốc ở All Work. Kiểm tra bốn ảnh trong `.proofTray` của mỗi bộ, phím mũi tên, phóng to, Back và chế độ giảm chuyển động. Trên điện thoại giữ dải ảnh dưới hình chính, tách khỏi Back. `PrintObjects` giữ các ứng dụng in. Reel có 25 ảnh riêng trước khi nhân bản để chạy vòng.

## About, CV và Contact

- [About](https://quanganh.framer.website/about) giữ tên, chân dung, hành trình từ in ấn đến sản phẩm, Explore my CV và Selected work. Chỉnh Portrait riêng ở About và Home. Giữ lớp `.qaCVCrop` cho ảnh lấy từ CV khi thiếu chân dung. Với ảnh riêng dùng khung tròn, cover và kiểm tra điểm lấy nét.
- [CV](https://quanganh.framer.website/cv) giữ màn hình CRT, Previous screen, Next screen, nút Print my CV, tương tác trên máy tính và Print résumé. Khi in, vô hiệu hóa nút cho đến khi xem được tờ in. Giữ Open full CV, mở tờ in sang Drive và Back to printer. Kiểm tra animation và liên kết, tránh tạo thêm hộp preview hoặc gửi lệnh tới máy in thật.
- [Contact](https://quanganh.framer.website/contact) và `#qa-contact` cuối Home dùng chung `AirMail` trong `GlassNav.tsx`. Kiểm tra cả hai nơi khi sửa `airStyle`, `PaperJet` hoặc `useMailFlight`. Giữ khung góc mảnh như hero, tiêu đề **Let’s talk.** căn giữa với Manrope và Dancing Script, máy bay giấy có vệt sáng, **Send a note**, mặt trời và bóng phản chiếu. Giữ khoảng trời thoáng, tránh đặt thẻ bưu thiếp lớn sau tiêu đề.
- Trên Home, tiêu đề là H2 dẫn tới `/contact`. Trên trang riêng, dùng H1. Bên dưới là câu gợi ý, nút email màu kem và nút **Copy email** nền tối, với Behance và bản quyền dưới khung. Lấy email từ props. Kiểm tra liên kết mailto, phản hồi sao chép và chọn thủ công khi bị chặn. Không gửi thư khi thử.
- Cuộn hết Home trên điện thoại và kiểm tra không còn nút của About sau menu. Thử 320, 390, 820 và 1200 px, kiểm tra chữ không đè máy bay, đường bay nối đúng đuôi, badge Framer không che liên kết. Giữ hỗ trợ giảm chuyển động.
- Không công khai design system nội bộ. Chỉ nhắc tên công ty trong lịch sử làm việc tại About. Giữ mã đăng nhập, link chỉnh sửa riêng, tài sản bảo mật và thông tin khách hàng ngoài gói chia sẻ.

## Kiểm tra và bàn giao

1. Chọn ít nhất một khung 360 hoặc 390, 820 và 1200 hoặc 1440 px. Thử thêm hai bên ngưỡng 620, 700, 740, 880, 1020 và 1030 px khi quy tắc này còn trong mã. Kiểm tra chữ dài, ảnh tải thật, tràn ngang, menu, trạng thái đầu trang, đang cuộn và chân trang. Ghi chính xác kích thước đã thử.
2. Thử các luồng liên quan bằng chuột, bàn phím và cảm ứng khi có thiết bị. Đảm bảo focus trở về nút mở, thanh cuộn được phục hồi và nút không bị lớp trang trí che. Kiểm tra route trực tiếp và khi điều hướng nội bộ.
3. Khi được yêu cầu xuất bản, đối chiếu đúng tên miền, trang và các thay đổi đang chờ. Xem Preview trước, dùng Update và mở lại URL công khai để xác nhận bằng dấu hiệu cụ thể. Phân biệt đã lưu nháp, đã xuất bản và chưa kiểm chứng.
4. Khi cập nhật tài liệu, thay mốc cũ bằng ngày, kích thước, trạng thái và hành vi thực sự quan sát được. Ghi rõ phần còn là đề xuất. Báo ngắn gọn đường dẫn, thay đổi, các màn đã thử và hạn chế còn lại.

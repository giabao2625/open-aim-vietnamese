<p align="center">
  <img src="app/build/icon.png" alt="Logo openVaim" width="128">
</p>

<h1 align="center">openVaim</h1>

<p align="center">
  Khởi động ngay trên những bản đồ bạn thực sự leo rank. Bot biết peek, flash và trade đồng đội. Miễn phí.<br>
  Lấy cảm hứng từ <a href="https://aimpro.world">AimPro</a>.
</p>

<details open>
<summary><b>Đọc bằng ngôn ngữ khác</b></summary>
<p align="center">
  <b>Tiếng Việt</b> | <a href="docs/readme/README.en.md">English</a> | <a href="docs/readme/README.zh-CN.md">简体中文</a> | <a href="docs/readme/README.ja.md">日本語</a> | <a href="docs/readme/README.ko.md">한국어</a> | <a href="docs/readme/README.tr.md">Türkçe</a> | <a href="docs/readme/README.es.md">Español</a> | <a href="docs/readme/README.pt-BR.md">Português</a>
</p>
</details>

<p align="center">
  <a href="https://discord.gg/W2RWG392Rm"><img src="https://img.shields.io/badge/Discord-tr%C3%B2%20chuy%E1%BB%87n%20c%C3%B9ng%20ch%C3%BAng%20t%C3%B4i-5865F2?logo=discord&logoColor=white" alt="Discord" height="28"></a>
  <a href="https://ko-fi.com/openvaim"><img src="https://img.shields.io/badge/Ko--fi-%E1%BB%A7ng%20h%E1%BB%99%20ch%C3%BAng%20t%C3%B4i-FF5E5B?logo=ko-fi&logoColor=white" alt="Ko-fi" height="28"></a>
</p>

<p align="center">
  <a href="https://github.com/unkwsr/open-aim/releases/latest"><img src="https://img.shields.io/github/v/release/unkwsr/open-aim?label=phi%C3%AAn%20b%E1%BA%A3n&color=e8333a" alt="Phiên bản mới nhất"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/gi%E1%BA%A5y%20ph%C3%A9p-MIT-44cc11" alt="Giấy phép MIT"></a>
  <a href="https://github.com/unkwsr/open-aim/releases"><img src="https://img.shields.io/github/downloads/unkwsr/open-aim/total?label=l%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=44cc11" alt="Lượt tải"></a>
  <img src="https://img.shields.io/badge/n%E1%BB%81n%20t%E1%BA%A3ng-Windows%2010%20%7C%2011-0078d4" alt="Windows 10 và 11">
</p>

<p align="center">
  <a href="https://github.com/unkwsr/open-aim/releases/latest/download/openVaim-Setup.exe"><b>Tải cho Windows</b></a>
  &nbsp;•&nbsp;
  <a href="#creator">Tạo bài tập</a>
  &nbsp;•&nbsp;
  <a href="https://github.com/unkwsr/open-aim/releases/latest">Có gì mới</a>
  &nbsp;•&nbsp;
  <a href="#run-from-source">Chạy từ mã nguồn</a>
</p>

<p align="center">Tham gia cùng chúng tôi trên</p>

<p align="center">
  <a href="https://discord.gg/W2RWG392Rm"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ko-fi.com/openvaim"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ủng hộ trên Ko-fi"></a>
  <a href="https://github.com/unkwsr/open-aim"><img src="https://img.shields.io/github/stars/unkwsr/open-aim?style=for-the-badge&logo=github&label=GitHub&color=24292f" alt="Sao GitHub"></a>
</p>

<p align="center">
  <img src="docs/images/v1.5/hero-pearl.webp" alt="Ván đấu openVaim trên bản đồ Pearl" width="100%">
</p>

## Mục lục

- [Tải về](#download)
- [Có gì mới ở bản 1.5](#whats-new-in-15)
- [Các bài tập](#scenarios)
- [Sảnh chờ và danh sách phát](#lobby-and-playlists)
- [Trình tạo bài tập](#creator)
- [Workshop cộng đồng](#community-workshop)
- [Đặc vụ và skin](#agents-and-skins)
- [Cài đặt](#settings)
- [Chạy từ mã nguồn](#run-from-source)
- [Chính sách ký mã](#code-signing-policy)
- [Giới thiệu](#about)

## Download

Tải **[openVaim-Setup.exe](https://github.com/unkwsr/open-aim/releases/latest/download/openVaim-Setup.exe)**, cài đặt, nhập cấu hình VALORANT của bạn và bắt đầu ngay.
Giữ nguyên độ nhạy, tâm ngắm và phím bấm.

Windows 10/11, mọi GPU hỗ trợ WebGL 2. Bản cập nhật chỉ tải phần thay đổi, dữ liệu của bạn vẫn được giữ nguyên.

### Mac

Dành cho máy Mac Apple Silicon chạy macOS 27. Tải `openVaim-mac.zip` từ [bản phát hành mới nhất](https://github.com/unkwsr/open-aim/releases/latest) có hỗ trợ, giải nén và mở ứng dụng. Không có trình cài đặt. Lần mở đầu tiên sẽ tải dữ liệu game (khoảng 5 GB, cần trống 20 GB).

Ứng dụng chưa được Apple công chứng (notarize), nên macOS sẽ chặn ở lần mở đầu tiên. Hãy cho phép tại **System Settings > Privacy & Security**.

Các ván tập chạy trên engine Windows thông qua [Mach9](https://github.com/athei/mach9), một bản build Wine cho Apple Silicon. Tính năng nhập bài tập từ Workshop vào trình chỉnh sửa hiện chưa hoạt động trên Mac.

## Whats new in 1.5

- Sảnh mới: chọn bản đồ và xem trước vị trí bot xuất hiện trước khi vào trận
- Danh sách phát (Playlists): xếp hàng chuỗi bài tập khởi động một lần và chia sẻ bằng mã
- Thêm bản đồ Fracture
- Thêm chế độ Aim Rush, Air Tracking, Bot Tracking
- Đấu chiêu cuối Iso và Counter Raze Ult (hạ gục Raze trước khi cô ấy đáp xuống)
- Thêm skin Mystbloom Phantom, Prime Kunai, Phaseguard Splitter

Xem ghi chú cập nhật đầy đủ tại: [releases](https://github.com/unkwsr/open-aim/releases).

## Scenarios

87 bài tập trên 12 bản đồ: Abyss, Ascent, Bind, Corrode, Fracture, Haven, Icebox, Lotus,
Pearl, Split, Summit, Sunset.

- **Pre-aim:** đẩy A Main như một round đấu thật, rà mọi góc phổ biến
- **Holds and retakes:** giữ site khi địch đẩy vào, hoặc retake thế 1vX
- **Anti-flash:** né flash rồi tung pha bắn trả (swing)
- **Tracking:** bám tâm theo những mục tiêu spam ADAD và bhop
- **Aim Rush:** địch tràn ra từ mọi hướng, chỉ việc nhấp chuột liên tục
- **Target Workshop:** gridshot và các bài luyện aim quen thuộc

Tùy chỉnh trình độ bot từ **Iron đến Radiant**. Ở bậc rank cao, bot sẽ bắn hạ bạn và kết thúc round đấu.

<p align="center">
  <img src="docs/images/vi/v1.5/lobby-icebox.webp" width="100%">
</p>

## Lobby and playlists

Chọn bản đồ, chọn bài tập và vào ngay. Có thể đổi độ dài round, bật chỉ headshot hoặc chọn súng.

Xếp các bài tập vào **danh sách phát (playlist)** để chạy liền mạch toàn bộ chuỗi khởi động. Gửi cho bạn bè qua mã `PL-`.

<table>
  <tr>
    <td width="50%"><img src="docs/images/vi/v1.5/map-picker.webp"></td>
    <td width="50%"><img src="docs/images/v1.5/playlists.png"></td>
  </tr>
</table>

## Creator

Tự tạo bài tập riêng trên bản đồ thật hoặc trong đấu trường trống.

- Đặt bot lên thùng, bục hoặc gờ cao và vẽ đường di chuyển cho chúng
- Nhiều kiểu bot: giữ góc (Holders), di chuyển ngang (Strafers), wide swing, lao vào (Rushers), Hunters đổi góc peek mỗi lần
- **Copycat:** ghi lại chuyển động của chính bạn và đấu với bot mô phỏng lối di chuyển đó
- Bot có thể flash, trade, jiggle, ngồi (crouch), chịu tối đa tới 1000 HP
- Vào vai Reyna, Iso hoặc Raze
- Tự dựng chướng ngại vật, đường dốc và thùng hộp

<p align="center">
  <img src="docs/images/vi/v1.5/creator-fracture.webp" width="100%">
</p>

<p align="center">
  <img src="docs/images/vi/v1.5/creator-new.webp" width="100%">
</p>

## Community workshop

Chơi bài tập do người khác tạo và đăng bài tập của riêng bạn.

- Đăng nhập bằng Discord để tải lên, thích (like) và đua top bảng xếp hạng
- Mỗi bài tập đều có mã riêng và bảng xếp hạng riêng
- Có mục Scenario of the Week và bài chọn lọc từ huấn luyện viên (coach picks)
- Tải bài tập về máy để chơi offline

<p align="center">
  <img src="docs/images/vi/v1.5/workshop.webp" width="100%">
</p>

## Agents and skins

Nhấn **N** giữa round để đổi sang Jett, Neon hoặc Chamber. Dash, updraft, Blade Storm, Headhunter, Tour de Force đều đầy đủ.

Các skin trong **Collection**: Champions, Kuronami, Primordium, RGX, Oni, Mystbloom cùng nhiều bộ khác, kèm âm thanh riêng, hiệu ứng kết liễu (finishers) và kiểm tra dao (knife inspects).

<p align="center">
  <img src="docs/images/vi/v1.5/agents.webp" width="100%">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/vi/v1.5/skin-vandal.webp"></td>
    <td width="50%"><img src="docs/images/vi/v1.5/skin-melee.webp"></td>
  </tr>
</table>

## Settings

- **Nhập từ VALORANT:** độ nhạy, hệ số nhân ADS/scope, tâm ngắm, phím bấm
- **Chuyển từ game khác sang?** Bộ quy đổi độ nhạy cho CS2, Apex, OW2, CoD, Destiny 2
- **FPS:** khớp màn hình, mở khóa (uncapped) hoặc tự đặt mức giới hạn
- **Ngôn ngữ:** Tiếng Anh, Tiếng Hàn, Tiếng Nhật, Tiếng Trung, Tiếng Nga, Tiếng Bồ Đào Nha, Tiếng Việt
- **Sau mỗi round:** tỷ lệ trúng đạn, biểu đồ sai số từng viên đạn và bản phát lại (replay) toàn bộ round
- Mọi thứ đều lưu trên PC của bạn. Chỉ cần internet khi dùng Workshop.

## Run from source

Cần [Node.js](https://nodejs.org) 20+ cùng file game trong `base/` và `app/site/`
(xem thêm tại [docs/game-files.md](docs/game-files.md)).

```bash
git clone [https://github.com/unkwsr/open-aim.git](https://github.com/unkwsr/open-aim.git)
cd open-aim/app
npm install
npm start
`npm run build` makes the installer. On a Mac, `OPENVAIM_MANIFEST=<the release's openVaim-manifest.json> npm run build:mac` makes the app. More in [docs/architecture.md](docs/architecture.md)
and [docs/scenario-format.md](docs/scenario-format.md).

Port 8000 taken? Start it with `--port=8001`.

## Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org).

Signed releases are built by [GitHub Actions](.github/workflows/windows-installer.yml) from this repository.

- Author, reviewer and approver: [unkwsr](https://github.com/unkwsr)

**Privacy:** openVaim connects to GitHub for game files, skins and updates, and to the openVaim Workshop server
for shared drills, playlists, leaderboards and replays. The AIMVAL card loads its clips from bambooz.dev, and
"Install AIMVAL" downloads AIMVAL's setup from GitHub. Your settings and training history are kept on your PC.

## About

openVaim is a free, non-profit project made for the VALORANT community. Its only goal is to make
VALORANT more fun for players who struggle with their aim, so they can get better at their own pace.

If you want to help, you can support openVaim on <a href="https://ko-fi.com/openvaim">Ko-fi</a>. Donations go to the Workshop server and development.

openVaim is not affiliated with, endorsed or sponsored by Riot Games. VALORANT and all related names,
maps and art belong to Riot Games.

---

<sub>
MIT licensed. Built with <a href="https://www.electronjs.org">Electron</a> and <a href="https://threejs.org">three.js</a>.
Fan project, not affiliated with or endorsed by Riot Games. VALORANT and its maps belong to Riot Games.
</sub>

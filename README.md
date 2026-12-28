# Kanban Workspace

A single-file Kanban and Scrum board application built with HTML, Tailwind CSS, and vanilla JavaScript. All data is persisted locally in the browser using `localStorage`, requiring no backend server or build step.

[ภาษาไทย](#ภาษาไทย) | [English](#english)

---

## English

### Overview

Kanban Workspace is a client-side project management board designed to run directly from a single HTML file (`kanban_workspace.html`). It provides multi-theme Glassmorphism styling, drag-and-drop task organization across desktop and touch devices, and customizable card details.

### Features

- **Multi-Theme System**: Includes 8 built-in themes (`Midnight Snow`, `Winter Frost`, `Cosmic Violet`, `Berry Magenta`, `Sonoma`, `Sequoia`, `Monterey`, `Ventura`) with smooth crossfade transitions.
- **First-Run Onboarding**: Guided setup wizard to select the display language (Thai / English) and preferred theme.
- **Responsive Navigation**: Floating collapsible sidebar on desktop viewports that adapts into a slide-out drawer on mobile screens.
- **Drag and Drop**: Supports card reordering and cross-column movement using both mouse pointers and touch long-press gestures, complete with drag ghost previews and column-colored drop indicators.
- **Card Detail Drawer**: Slide-over editor for managing titles, descriptions, checklists, labels, and cover images with pan and zoom adjustments.
- **Local Persistence**: Boards, columns, cards, and user preferences are saved automatically to `localStorage`.

### Quick Start

1. Download or clone the repository.
2. Open `kanban_workspace.html` in any modern web browser.
3. No installation, bundler, or server is required.

### Configuration & Storage

All application state is stored under the browser's `localStorage`:
- `kanban_app_settings`: Stores active language, theme selection, and layout preferences.
- Board and card records are synced immediately on every change.

To reset the application, clear the site's `localStorage` from your browser developer tools.

### Requirements

- A modern browser with CSS `backdrop-filter` and `localStorage` support.
- Internet connection on initial load for CDN assets (Tailwind CSS, Lucide Icons, and Google Fonts).

---

## ภาษาไทย

### ภาพรวม

Kanban Workspace เป็นเว็บแอปพลิเคชันกระดานจัดการงานแบบ Kanban และ Scrum ในไฟล์ HTML เดียว (`kanban_workspace.html`) ข้อมูลทั้งหมดถูกบันทึกไว้ใน `localStorage` ของเบราว์เซอร์โดยตรง ไม่ต้องติดตั้งเซิร์ฟเวอร์หรือขั้นตอน Build ใด ๆ

### ความสามารถหลัก

- **ระบบธีม 8 รูปแบบ**: รองรับธีม `Midnight Snow`, `Winter Frost`, `Cosmic Violet`, `Berry Magenta`, `Sonoma`, `Sequoia`, `Monterey` และ `Ventura` พร้อมเอฟเฟกต์การเปลี่ยนสีแบบ Crossfade
- **หน้าตั้งค่าเริ่มต้น (Onboarding)**: เลือกภาษา (ไทย / อังกฤษ) และธีมที่ต้องการได้ตั้งแต่เปิดใช้งานครั้งแรก
- **เมนูนำทางแบบ Responsive**: Sidebar แบบลอยตัวที่พับเก็บได้บนหน้าจอเดสก์ท็อป และปรับเป็น Mobile Drawer บนหน้าจอมือถือ
- **Drag and Drop**: ลากวางการ์ดข้ามคอลัมน์หรือจัดลำดับใหม่ได้ทั้งด้วยเมาส์และนิ้วสัมผัส (Long-press) พร้อมเงาตัวอย่างการ์ดและเส้นนำทางสีตามคอลัมน์
- **หน้าต่างแก้ไขรายละเอียด (Detail Drawer)**: แผงด้านข้างสำหรับแก้ไขชื่อ รายละเอียด Checklist ป้ายกำกับ และรูปปกที่รองรับการเลื่อน (Pan) และซูม (Zoom)
- **บันทึกข้อมูลอัตโนมัติ**: ข้อมูลบอร์ด คอลัมน์ การ์ด และการตั้งค่าทั้งหมดถูกจัดเก็บลงใน `localStorage` ทันทีที่มีการแก้ไข

### การเริ่มต้นใช้งาน

1. ดาวน์โหลดหรือ Clone โค้ดโปรเจกต์
2. ดับเบิลคลิกเปิดไฟล์ `kanban_workspace.html` ด้วยเว็บเบราว์เซอร์สมัยใหม่
3. สามารถใช้งานได้ทันทีโดยไม่ต้องติดตั้งแพ็กเกจหรือรันเซิร์ฟเวอร์

### การจัดเก็บข้อมูล

ข้อมูลทั้งหมดถูกเก็บไว้ใน `localStorage` ของเบราว์เซอร์:
- `kanban_app_settings`: เก็บค่าภาษา ธีม และการตั้งค่าหน้าจอ
- ข้อมูลบอร์ดและการ์ดจะอัปเดตอัตโนมัติทุกครั้งที่มีการเปลี่ยนแปลง

หากต้องการล้างข้อมูลเพื่อเริ่มต้นใหม่ ให้ลบค่า `localStorage` ผ่าน Developer Tools ของเบราว์เซอร์

### ข้อกำหนด

- เว็บเบราว์เซอร์สมัยใหม่ที่รองรับ CSS `backdrop-filter` และ `localStorage`
- การเชื่อมต่ออินเทอร์เน็ตสำหรับโหลดไลบรารีจาก CDN (Tailwind CSS, Lucide Icons และ Google Fonts)

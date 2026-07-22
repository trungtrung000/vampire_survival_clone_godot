# GAME DESIGN DOCUMENT
## VPS_Clone — Top-down Survival Auto-Battler (Vampire Survivors-like)

---

## 1. TỔNG QUAN (Game Overview)

| Mục | Nội dung |
|---|---|
| Tên project | VPS_Clone |
| Thể loại | Top-down Survival / Auto-battler / Roguelite (thể loại "bullet heaven", cùng dòng với *Vampire Survivors*) |
| Góc nhìn | 2D top-down |
| Nền tảng | PC (độ phân giải cửa sổ 1280×720, viewport gốc 640×360 — pixel art scale x2) |
| Engine | Godot 4.4 |
| Phiên game | Single player |
| Vòng lặp cốt lõi | Sinh tồn qua thời gian → tiêu diệt quái → nhặt EXP/vàng → lên cấp → chọn vũ khí/tăng chỉ số → boss/quái tinh anh → chết hoặc sống sót → nhận vàng → nâng cấp vĩnh viễn (meta progression) → chơi lại mạnh hơn |

### 1.1 Câu chuyện một câu (One-line pitch)
Người chơi đứng giữa một khu rừng bị quái vật bao vây; vũ khí tự động tấn công, người chơi chỉ cần di chuyển né tránh và chọn nâng cấp mỗi khi lên cấp, mục tiêu là sống sót càng lâu càng tốt trong khi quái ngày càng đông và mạnh.

### 1.2 Người chơi mục tiêu
- Người chơi thích thể loại "auto-battler", thích cảm giác build độ mạnh tăng dần (power fantasy), chơi ngắn (10–20 phút/run), phù hợp chơi giải trí nhiều lần (session ngắn, replayability cao nhờ yếu tố ngẫu nhiên + random build).

---

## 2. CORE GAMEPLAY LOOP

```
[Bắt đầu run] 
   → Chọn nhân vật (mỗi nhân vật có chỉ số nền + vũ khí khởi đầu riêng)
   → Vào map, quái spawn liên tục quanh người chơi theo thời gian
   → Vũ khí TỰ ĐỘNG tấn công quái gần nhất — người chơi chỉ điều khiển DI CHUYỂN
   → Quái chết rơi Gem (EXP) / Vàng / Rương / vật phẩm hồi máu
   → Người chơi nhặt EXP → đầy thanh EXP → LEVEL UP
   → Màn hình pause, hiện 3–4 lựa chọn nâng cấp (vũ khí mới / nâng cấp vũ khí có sẵn / item bị động)
   → Người chơi chọn 1 → tiếp tục chơi
   → Theo mốc thời gian: quái tinh anh (elite) xuất hiện, mật độ quái tăng, có "pattern spawn" (spawn 50 quái cùng lúc)
   → Người chơi chết (máu = 0) → Game Over → cộng vàng đã nhặt vào kho vàng vĩnh viễn
   → Về Main Menu → dùng vàng nâng "Skill Tree" (buff vĩnh viễn) → bắt đầu run mới, mạnh hơn run trước
```

**Vì sao loop này hoạt động (giải thích cho fresher):**
- Người chơi luôn có cảm giác "mỗi giây đều đang mạnh lên" (level, item, evolution) → giữ dopamine liên tục, đây là cơ chế cốt lõi khiến thể loại "bullet heaven" gây nghiện.
- Cái chết không "mất trắng" vì vàng nhặt được vẫn giữ lại cho meta-progression → giảm frustration, khuyến khích chơi lại (loop roguelite kinh điển).

---

## 3. NHÂN VẬT & DI CHUYỂN (Player)

### 3.1 Điều khiển
- 4 hướng di chuyển (WASD / phím mũi tên) — không có nút tấn công, không có dash/né riêng ở bản hiện tại.
- Nhân vật tự động quay hướng theo trục X di chuyển (lật sprite trái/phải), có animation `idle` / `run` theo từng nhân vật.

### 3.2 Chỉ số người chơi (Player Stats)
Đây là bộ chỉ số lõi chi phối toàn bộ build, fresher designer cần hiểu rõ vì mọi vũ khí/item sau này đều cộng dồn vào đây:

| Stat | Ý nghĩa | Ảnh hưởng |
|---|---|---|
| `max_health` | Máu tối đa | Sinh tồn |
| `health` | Máu hiện tại | Bằng 0 → chết |
| `recovery` | Hồi máu/giây | Hồi máu passive theo thời gian |
| `armor` | Giáp | Giảm sát thương nhận theo công thức phi tuyến (xem 3.3) |
| `move_speed` | Tốc độ di chuyển | Né quái |
| `might` | Sức mạnh | Hệ số nhân sát thương gây ra (buff toàn bộ vũ khí) |
| `area` | Phạm vi | Tăng bán kính/kích thước hiệu ứng vũ khí, tăng khoảng cách phát hiện quái gần nhất |
| `magnet` | Từ trường | Tăng bán kính hút Gem/vàng tự động |
| `growth` | Tăng trưởng | Nhân thêm % EXP nhận được |
| `luck` | May mắn | Tăng cơ hội rơi đồ hiếm, tăng số lựa chọn khi level up, tăng damage crit từ quái |
| `gold` | Vàng | Tiền tệ trong run, cộng dồn vào kho vĩnh viễn khi chết |

### 3.3 Công thức nhận sát thương (Damage Formula)
```
damage_thực_nhận = max( amount² / (amount + armor) , 1 )
```
- Đây là công thức giảm sát thương kiểu "diminishing returns": giáp càng cao, giảm sát thương càng hiệu quả nhưng không bao giờ về 0 (luôn nhận tối thiểu 1 dmg) → tránh người chơi trở nên bất tử tuyệt đối.
- **Ghi chú cho fresher:** đây là điểm hay để phân tích trong GDD của bạn — công thức phi tuyến giúp giáp "cảm giác mạnh" ở early game nhưng có hồi ở late game khi quái damage cao dần.

### 3.4 Level & EXP
- Nhặt Gem (đá quý) rơi từ quái → cộng EXP theo `growth`.
- Đầy thanh EXP → Level +1, thanh EXP tối đa tăng dần theo công thức: `max_EXP += max_EXP/4 * (1 + level/5)` (độ khó tăng lên cấp càng cao).
- Mỗi lần lên cấp → hiện màn hình chọn nâng cấp (pause game).

### 3.5 Cái chết
- Máu = 0 → dừng toàn bộ game (`pause`), hiện màn hình Game Over.

---

## 4. NHÂN VẬT CHỌN CHƠI (Character Select)

Mỗi Character (`Character.tres`) định nghĩa:
- Tên, icon, giá mở khoá (cost — mua bằng vàng vĩnh viễn)
- Bộ animation riêng
- Base Stats riêng (buff/debuff khởi điểm)
- Vũ khí khởi đầu riêng (Starting Weapon)

*(Hiện project chỉ có 1 nhân vật mẫu "Green Man" — đây là chỗ tốt để bạn, fresher designer, thiết kế thêm 3–5 nhân vật với playstyle khác nhau, ví dụ: nhân vật máu trâu, nhân vật tốc độ cao, nhân vật luck cao...)*

---

## 5. HỆ THỐNG VŨ KHÍ (Weapon System)

### 5.1 Cấu trúc chung
Tất cả vũ khí kế thừa từ `Item` → `Weapon`, có các thuộc tính:
- `damage`, `speed` (tốc độ đạn/hiệu ứng), `cooldown` (thời gian hồi chiêu)
- `upgrades: Array[Upgrade]` — mỗi vũ khí có tối đa **5 cấp** (level 1 khởi đầu + tối đa 5 lần upgrade tuỳ vũ khí), mỗi cấp cộng thêm damage/cooldown/speed
- `item_needed` + `evolution` — cơ chế **tiến hoá (Evolution)**: khi vũ khí đạt max level VÀ người chơi đang mang đúng passive item yêu cầu → vũ khí có thể tiến hoá thành bản mạnh hơn hẳn (cơ chế đặc trưng của thể loại này, tạo mục tiêu build cụ thể cho người chơi)

### 5.2 Danh sách vũ khí hiện có trong project (11 vũ khí)
| Vũ khí | Loại cơ chế (dựa theo tên/script liên quan) |
|---|---|
| SwordWand | Cận chiến / kiếm tự vung (Melee_Attack) |
| GrandWand | Đạn bắn thẳng (Projectile / SingleShot) |
| Wand1 | Đạn bắn thẳng cơ bản |
| MagicBook | AutoShot — tự bắn theo chu kỳ |
| WizardBook | Circular Weapon — vũ khí xoay quanh người chơi |
| Lightning | Sét đánh ngẫu nhiên trúng quái trong tầm |
| MagicField | Damaging Area — vùng sát thương liên tục |
| DeathZone | Multi Damage Area — nhiều vùng sát thương |
| FlareVortex | Hiệu ứng khu vực/xoáy |
| SwordSummoner | Triệu hồi kiếm tấn công |
| Sword | Kiếm cận chiến cơ bản |

**Nhóm cơ chế nền tảng (patterns) dùng để xây vũ khí mới:**
1. **Projectile** — bắn đạn theo hướng gần nhất/ngẫu nhiên
2. **Melee/Slash** — vung vũ khí theo hình cung quanh người chơi
3. **Circular Weapon** — vật thể xoay vòng quanh người chơi, gây damage khi chạm
4. **Damaging Area / Multi Damaging Area** — vùng đất gây damage theo thời gian (DoT AoE)
5. **Lightning** — chọn ngẫu nhiên quái trong tầm để gây sát thương tức thời
6. **AutoShot** — tự động bắn theo cooldown không cần nhắm

---

## 6. VẬT PHẨM BỊ ĐỘNG (Passive Items)

Passive Item không tấn công, chỉ cộng thẳng vào Player Stats (giống hệ thống ở mục 3.2), có tối đa **5 cấp** nâng cấp mỗi loại.

Danh sách hiện có (9 item):
| Item | Stat cộng |
|---|---|
| Health | max_health |
| Armor | armor |
| Recovery | recovery |
| Speed | move_speed |
| Might | might |
| AttackRange | area |
| Magnet | magnet |
| Growth | growth |
| Luck Charm | luck |

---

## 7. HỆ THỐNG LEVEL-UP / CHỌN NÂNG CẤP (Upgrade Selection)

- Khi level up hoặc mở rương (Chest), game **pause** và hiện danh sách lựa chọn.
- Số lượng lựa chọn mặc định là **3**, có xác suất +1 lựa chọn (thành 4) dựa theo chỉ số `luck` của người chơi — công thức:
  ```
  chance_có_thêm_lựa_chọn = 1 - (1 / luck)
  ```
- Logic chọn ngẫu nhiên ưu tiên: vũ khí/item **đã sở hữu và còn có thể nâng cấp** trước, sau đó mới đến vũ khí/item **chưa sở hữu** (nếu còn slot trống).
- Số **slot vũ khí** và **slot passive item** tối đa là giới hạn cố định (xem UI `Weapons` / `PassiveItems` HBoxContainer) — đây là điểm ép người chơi phải đưa ra lựa chọn đánh đổi (trade-off), không thể sở hữu tất cả mọi thứ trong 1 run.

---

## 8. RƯƠNG BÁU (Chest / Loot Box)

- Quái tinh anh (elite) chết luôn rơi **Rương** thay vì Gem thường.
- Mở rương → random 3 phần thưởng theo độ hiếm, xác suất trọng số (weighted random) với trọng số gốc `[Legendary: 5, Epic: 2, Rare: 1]` (số càng nhỏ càng hiếm), và trọng số hiếm bị nhân thêm theo `luck`.
- Mỗi phần thưởng: nếu còn vũ khí/item chưa max cấp → tự động nâng cấp 1 cấp cho item đó; nếu không còn gì để nâng → quy đổi thành vàng.

---

## 9. QUÁI VẬT & SPAWN SYSTEM (Enemy & Spawner)

### 9.1 Chỉ số quái
Mỗi loại quái (`Enemy` resource) có: `title`, `texture`, `health`, `damage`, `speed`, `drop` (danh sách vật phẩm có thể rơi).

### 9.2 Quái tinh anh (Elite)
- Khi `elite = true`: quái được nhân **x1.5 kích thước, x1.5 máu, x2 damage**, có viền sáng (outline shader) để người chơi dễ nhận biết từ xa — nguyên tắc UX quan trọng: *nguy hiểm phải nhìn thấy được ngay lập tức (readability)*.

### 9.3 Spawner — độ khó tăng dần theo thời gian
- Cứ mỗi giây, số quái spawn thêm = `(giây hiện tại trong phút) % 20` → quái tăng dần rồi reset theo chu kỳ 20 giây, tạo nhịp độ "dồn dập rồi dịu bớt" liên tục.
- Loại quái spawn ra được chọn theo **phút hiện tại** (`Minute`) trong mảng `enemy_types` → phút sau luôn mở ra loại quái mới/mạnh hơn (progression độ khó theo cột mốc thời gian, không phải theo level người chơi).
- Damage của quái còn được nhân thêm theo **level người chơi**: `damage *= (1 + player.level / 5)` → đảm bảo người chơi lên cấp nhanh cũng không "quá dễ" (dynamic difficulty gắn với sức mạnh người chơi, không chỉ theo thời gian).
- Giới hạn tối đa **400 quái cùng lúc** trên màn hình (để không vỡ hiệu năng) — quái mới sẽ không spawn thêm nếu đã đạt giới hạn, trừ quái tinh anh (elite luôn được spawn).
- Quái ở quá xa người chơi (>1500px) sẽ tự biến mất (trừ elite) để tối ưu hiệu năng và vì không còn đe doạ trực tiếp.
- Có "Pattern Spawn" — sự kiện đặc biệt phun ra **50 quái cùng lúc** ở một mốc thời gian (tạo cảm giác "làn sóng lớn", climax tạm thời).
- Có mốc riêng để spawn **vật thể phá huỷ được** (destructible — ví dụ thùng gỗ, thường dùng làm nguồn rơi vàng/vật phẩm phụ).

---

## 10. VẬT PHẨM RƠI (Pickup / Drop System)

| Vật phẩm | Chức năng |
|---|---|
| Gem (xanh/tím/đỏ/vàng) | Cộng EXP, mỗi màu có giá trị khác nhau (độ hiếm quái quyết định gem gì rơi) |
| Gold / Coin | Cộng vàng trong run |
| Chest | Mở ra bảng chọn phần thưởng (mục 8) |
| Sandwich | Vật phẩm hồi máu |
| Vaccum (Nam châm) | Hút toàn bộ vật phẩm trên map về phía người chơi ngay lập tức |
| Death | (vật phẩm đặc biệt — theo tên, khả năng là "sát thủ tử thần" hoặc bomb dọn màn hình, cần bạn xác nhận lại trong game khi test) |

Cơ chế hút đồ (Magnet): vật phẩm chỉ tự bay về phía người chơi khi vào trong bán kính `magnet` (đã cộng dồn từ stats) hoặc khi bị kích hoạt bởi Vaccum.

---

## 11. META-PROGRESSION — SKILL TREE VĨNH VIỄN

Đây là hệ thống giữ chân người chơi quay lại giữa các run (retention), tách biệt hoàn toàn với progression trong 1 run:

- Vàng nhặt được trong run **không mất khi chết** — được cộng vào kho vàng lưu trong file save (`user://player_data.cfg`, khởi điểm 1000 vàng).
- Người chơi dùng vàng ở Skill Tree (ngoài màn chơi) để **mở khoá vĩnh viễn** các node buff stat (cộng dồn `max_health`, `recovery`, `armor`, `move_speed`, `might`, `area`, `magnet`, `growth`...).
- Các buff này được cộng vào **mọi run sau đó**, bất kể chọn nhân vật nào (`Persistence.gain_bonus_stats`).
- Dữ liệu Skill Tree lưu dạng mảng lồng nhau (branch → node bật/tắt) trong cùng file save.

---

## 12. UI / HUD

Theo cấu trúc scene, HUD trong màn chơi gồm:
- Thanh máu (Health Bar)
- Thanh EXP + hiển thị Level
- Chỉ số phụ hiển thị trực tiếp: Recovery (R), Armor (A), Might (M)
- Số vàng hiện tại
- Bộ đếm thời gian sống sót (Phút:Giây)
- Khu vực slot vũ khí đang trang bị & slot passive item đang trang bị
- Popup số sát thương nổi lên khi đánh trúng quái (damage number), đổi màu đỏ + hiệu ứng máu khi chí mạng (crit theo `luck`)
- Màn hình Game Over (khi máu về 0)
- Bảng chọn nâng cấp khi Level Up (pause game)
- Giao diện Rương báu

Ngoài màn chơi:
- Main Menu
- Màn chọn nhân vật (Character List)
- Màn Skill Tree (nâng cấp vĩnh viễn)
- Options (cài đặt)
- Report/Kết quả sau mỗi run (thời gian sống, vàng kiếm được...)

---

## 13. ÂM THANH & HÌNH ẢNH (Art & Audio hiện có trong project)

- **Art:** Tileset rừng top-down pixel-art (bộ "TopDownFantasy Forest"), sprite quái dạng "mob 1–17" (2 biến thể mỗi loại: v1/v2, hỗ trợ sẵn cho việc thêm biến thể màu/độ hiếm).
- **Shader:** hiệu ứng "burn" (quái tan biến khi chết), "outline" (đánh dấu elite), "rainbow" (có thể dùng cho vật phẩm hiếm/legendary).
- **Nhạc:** bộ nhạc nền "Pixel Music Pack" (nhiều track .mp3, phong cách chiptune/pixel).
- Hệ thống hạt (Particle FX pool) dùng cho bụi khi chạy, máu khi crit, hiệu ứng đánh trúng.

---

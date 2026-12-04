# Rà soát so sánh 2026-11-18 → 2026-12-04 (ELAPSED 16 ngày)

> Tự động sinh bởi `vr_compare.py`. Chưa có gì được ghi vào DB.

## 1. Kiểm dữ liệu đầu vào
- Dòng đọc được D2: **200** · số UI game: **200** · khớp: **True**
- D1 = snapshot 2026-11-18, 199 dòng **đã lưu** (không phải số trong game).
- Power giảm đơn điệu theo thứ tự đọc: **True** · bộ ba trùng: **0**
- Phủ cặp dòng liền kề: **198/199** — thiếu tại cặp [105]
- `aliases.json` as_of = 2026-11-18 (phải bằng ngày D1: **True**)
- Phương trình cân đối: {'D2 == matched + D2-only': True, 'D1 == matched + D1-only': True, 'D2 == D1 - left + new (+excluded)': True}

## 2. Loại ngày
- pass1_rate 0.95 (thường > 0.95) · turnover 0.035 (thường < 0.05) · pool_size 90 (thường < 100)
- Chế độ ngày đặc biệt: **False**
- Nhóm đối chứng Pass 1: n=190, median 4.5065%, p90 11.4248%, max 25.1181% → **KP_CEIL 27.6299%** (max of 190-pair control group x 1.1)
- Tỷ lệ Act tụt < 500k trong nhóm đối chứng: 3.2% → tín hiệu rejoin Act≈0 dùng được
- Pass 1/2/3: {1: 190, 2: 6, 3: 0} · RANK_WIN 50

## 3. Cần Ha xác nhận
### 3.1 Đổi tên (người cũ, giữ ID)
- **R350-0106** `MiaMoR` → `彡MiaMoR彡` (dòng D2 72): renamed (Pass 2): dPower +0.51%, dKP +8.3198%, name similarity 0.86, competitors 5, neighbourhood_size 148
- **R350-0044** `Хам` → `KatälønEc` (dòng D2 114): renamed (Pass 2): dPower +5.27%, dKP +7.4807%, name similarity 0.78, competitors 1, neighbourhood_size 33
- **R350-0195** `llllllllllll` → `Zvyagovna` (dòng D2 186): renamed (Pass 2): dPower +3.97%, dKP +11.3381%, name similarity 0.78, competitors 0, neighbourhood_size 16

### 3.2 Rejoin (dùng lại ID gốc) và 3.3 người mới
- Dòng D2 184 `SEXY COOKIE 2` P 125,545,954 KP 1,460,986,712 Act 212,700: ứng viên rejoin: R350-0194 `NET SOE DJSTAR` (vắng từ 2026-09-06, 89 ngày, dKP 6.262% = 0.07%/ngày, dPower 2.97%); R350-0139 `VotTakVot` (vắng từ 2026-09-06, 89 ngày, dKP 20.466% = 0.23%/ngày, dPower -17.68%); R350-0166 `RoryWest` (vắng từ 2026-09-06, 89 ngày, dKP 20.839% = 0.234%/ngày, dPower -4.76%); R350-0168 `Nana阿阿` (vắng từ 2026-09-06, 89 ngày, dKP 26.354% = 0.296%/ngày, dPower -11.98%); R350-0178 `Cute foggy` (vắng từ 2026-09-06, 89 ngày, dKP 35.792% = 0.402%/ngày, dPower -9.14%)
- Dòng D2 191 `Legion XI` P 118,207,583 KP 457,391,301 Act 1,702,800: ứng viên rejoin: R350-0218 `Avendor` (vắng từ 2026-09-06, 89 ngày, dKP 2.981% = 0.033%/ngày, dPower 2.96%); R350-0180 `Boroda 40 Rus` (vắng từ 2026-09-06, 89 ngày, dKP 4.462% = 0.05%/ngày, dPower -15.4%); R350-0241 `BonniE义Cookie` (vắng từ 2026-09-06, 89 ngày, dKP 14.237% = 0.16%/ngày, dPower 50.89%, CÙNG ID này cũng khớp dòng [197] → chưa giải quyết); R350-0205 `ArKi` (vắng từ 2026-09-06, 89 ngày, dKP 15.723% = 0.177%/ngày, dPower -26.71%); R350-0235 `Легионx` (vắng từ 2026-09-06, 89 ngày, dKP 20.768% = 0.233%/ngày, dPower 2.0%)
- Dòng D2 197 `SEXY COOKIE` P 75,328,851 KP 411,293,351 Act 2,419,000: ứng viên rejoin: R350-0241 `BonniE义Cookie` (vắng từ 2026-09-06, 89 ngày, dKP 2.723% = 0.031%/ngày, dPower -3.84%, CÙNG ID này cũng khớp dòng [191] → chưa giải quyết); R350-0216 `Джамбо123` (vắng từ 2026-09-06, 89 ngày, dKP 26.45% = 0.297%/ngày, dPower -30.89%); R350-0246 `FEiiN` (vắng từ 2026-09-06, 89 ngày, dKP 29.474% = 0.331%/ngày, dPower -23.64%); R350-0239 `Легион67` (vắng từ 2026-09-06, 89 ngày, dKP 69.21% = 0.778%/ngày, dPower 10.32%); R350-0219 `Ultralisk` (vắng từ 2026-09-06, 89 ngày, dKP 108.057% = 1.214%/ngày, dPower -6.48%)
- Dòng D2 199 `легион4` P 56,348,472 KP 95,559,947 Act 1,636,100: ứng viên rejoin: R350-0243 `легион4` (vắng từ 2026-09-06, 89 ngày, dKP 0.201% = 0.002%/ngày, dPower 3.79%); R350-0237 `Veterok116` (vắng từ 2026-09-06, 89 ngày, dKP 13.302% = 0.149%/ngày, dPower -18.24%); R350-0221 `Крез` (vắng từ 2026-09-06, 89 ngày, dKP 55.612% = 0.625%/ngày, dPower -14.36%); R350-0222 `MirrKa` (vắng từ 2026-08-24, 102 ngày, dKP 76.659% = 0.752%/ngày, dPower 0.3%); R350-0244 `Троцкий` (vắng từ 2026-09-06, 89 ngày, dKP 261.615% = 2.939%/ngày, dPower 30.37%)

### 3.4 Chưa giải quyết (không được ghi là đã khớp)
- R350-0255 `VasilyES` ? `FORSALE`: renamed (Pass 2): dPower +1.86%, dKP +4.9375%, name similarity 0.40, competitors 1, neighbourhood_size 33; UNIQUENESS: FAILED
- R350-0137 `El vengador` ? `XxBlodreinaxX`: renamed (Pass 2): dPower +5.06%, dKP +6.8388%, name similarity 0.33, competitors 5, neighbourhood_size 148; UNIQUENESS: FAILED
- R350-0128 `Laland` ? `MR BIn`: renamed (Pass 2): dPower +3.35%, dKP +5.3883%, name similarity 0.33, competitors 4, neighbourhood_size 148; UNIQUENESS: FAILED

## 4. Rời tộc
- R350-0107 `SPUDIman` P 153,898,205 KP 1,086,618,365 — bằng chứng **A**: Power falls between D2 rows 127 UNITY (154,187,462) and 128 RAIJIN (153,794,774), observed adjacent in the same panel: YES
- R350-0268 `Ksatras` P 127,725,821 KP 2,109,147,715 — bằng chứng **A**: Power falls between D2 rows 182 kwitchypoo (128,208,967) and 183 Пуша (126,161,003), observed adjacent in the same panel: YES
- R350-0275 `dimon29epta` P 119,015,229 KP 3,236,827,577 — bằng chứng **A**: Power falls between D2 rows 190 DaVoRa (119,997,169) and 191 Legion XI (118,207,583), observed adjacent in the same panel: YES

## 5. Điểm bất thường cần Ha để mắt (đã khớp nhưng đáng ghi chú)
- [act_reset] R350-0011 `WithLove` → `WithLove`: Act 5,200 -> 1,000 (leave/rejoin?)
- [power_drop_gt20] R350-0103 `xxx LEGACY xxx` → `xxx LEGACY xxx`: Power -21.9% (normal for a heavy fighter; KP did not drop)
- [act_reset] R350-0217 `kira mean count` → `kira mean count`: Act 3,640,200 -> 0 (leave/rejoin?)

## 6. Câu hỏi gửi Ha
1. Xác nhận `capture_date` và số thành viên trên UI game (nếu chưa).
2. Xác nhận / bác từng cặp ở 3.1, từng ứng viên ở 3.2, và cách xử lý từng ca ở 3.4.
3. Có dòng nào ở D2 cần loại khỏi DB không (farm, dòng chưa rõ)?
4. Đồng ý các ca rời tộc ở mục 4?

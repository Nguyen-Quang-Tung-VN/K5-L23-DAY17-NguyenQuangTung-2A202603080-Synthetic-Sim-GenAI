# Ảnh sinh bằng AI

- **Model / công cụ:**
  - Sinh ảnh: **Google Gemini Image Generation** (`gemini-3.1-flash-image` cho 15 ảnh đầu và **Gemini web app** cho 12 ảnh tiếp theo; cùng kích thước `1376×768`, tỷ lệ 16:9 góc nhìn dashcam).
  - Gán nhãn: Quy trình *Human-in-the-Loop* — pre-label tự động bằng `YOLO11x` (`imgsz=1280`) map 3 lớp (`person`, `car`/`truck` → `car`, `bus`), sau đó rà soát từng ảnh, lọc box nhiễu/trùng, chỉnh cờ `occluded` và hoàn thiện trên công cụ `scripts/label_ai.py` (`out/label_ai.html`) xuất chuẩn `CVAT for images 1.1` (`ai_images/boxes.xml`).

- **Prompt (ghi các prompt đã dùng):**
  - *Khung phong cách chung cho cả 5 nhóm:* `photorealistic 16:9 wide-angle car dashcam photo looking forward from behind a windshield, realistic Vietnamese street architecture, natural lighting and camera optics, clear separation of vehicles and people, no HUD text, no timestamps, no watermark.`
  - **Nhóm G1 · Trẻ em xuất hiện từ sau xe buýt đang đỗ (5 ảnh: `g1_01.jpg`–`g1_05.jpg`):**
    1. `g1_01`: Hanoi residential avenue in overcast daylight; yellow-and-red Hanoi city bus parked on right curb; schoolboy with backpack stepping out from behind the front of the parked bus; white sedan ahead in left lane.
    2. `g1_02`: Ho Chi Minh City tree-lined neighborhood street in bright morning light; green-and-white Saigon city bus stopped on right; young girl in school uniform stepping out from behind the rear corner of the bus onto crosswalk; silver hatchback parked ahead.
    3. `g1_03`: Da Nang wide residential street in late afternoon warm sunlight; blue-and-white city bus parked along right sidewalk; small boy running out from behind the bus toward middle of road; dark sedan approaching in opposite lane.
    4. `g1_04`: Vietnamese suburban town road near school gate in soft daylight; white-and-orange commuter bus parked on right; two schoolchildren emerging from behind the bus into the road; white SUV ahead on left.
    5. `g1_05`: Hanoi old residential street with yellow colonial-style walls and green trees; blue-and-yellow Vietnamese city bus stopped on right; child in bright red shirt stepping out from behind parked bus; gray sedan ahead.
  - **Nhóm G2 · Đêm mưa, người băng qua đường (5 ảnh: `g2_01.jpg`–`g2_05.webp`):**
    1. `g2_01`: Hanoi downtown street at night in heavy rain, streetlights and red taillight reflections on wet asphalt; pedestrian in dark raincoat holding umbrella crossing zebra crosswalk; yellow-red city bus on right and white sedan ahead.
    2. `g2_02`: Rainy Hanoi boulevard at night, falling rain streaks illuminated by headlights; two pedestrians in raincoats hurrying across wet road; silver SUV and black car ahead.
    3. `g2_03`: Ho Chi Minh City street at night in pouring rain, vivid reflections on wet asphalt; pedestrian crossing near a green city bus on right lane; two cars ahead with glowing brake lights.
    4. `g2_04`: Vietnamese urban intersection at night in heavy rain; pedestrian in bright yellow raincoat poncho crossing wet zebra crosswalk; white delivery van and dark sedan stopped at traffic light; motorbike rider in raincoat on right.
    5. `g2_05`: Nighttime Vietnamese commercial street in steady rain; woman holding umbrella crossing left-to-right illuminated by headlights; parked city bus on left and two sedans ahead on glistening wet asphalt.
  - **Nhóm G3 · Ngõ hẹp ban ngày, nhiều người và xe đỗ (5 ảnh: `g3_01.jpg`–`g3_05.webp`):**
    1. `g3_01`: Narrow Hanoi residential alley (`ngõ`) in overcast daylight; white hatchback and silver sedan parked tightly along right wall; three residents walking on left toward camera; parked motorbikes near house doors.
    2. `g3_02`: Sunny Ho Chi Minh City narrow alleyway (`hẻm`) with dappled shadows; black compact SUV parked half on right curb; two pedestrians carrying grocery bags ahead and one scooter rider approaching.
    3. `g3_03`: Narrow Vietnamese neighborhood lane in morning sunlight; gray sedan parked left and small white delivery van stopped right; four pedestrians walking along both edges.
    4. `g3_04`: Narrow old Hanoi residential alley with yellow-painted houses and overhead power lines in soft daylight; red compact car parked right; woman walking with child and elderly man along left edge.
    5. `g3_05`: Narrow Vietnamese neighborhood alley with small cafes and noodle shops in midday light; blue sedan and white hatchback parked along one side; three pedestrians walking near parked cars and one motorbike rider ahead.
  - **Nhóm G4 · Sương mù hoặc ngược sáng (6 ảnh: 3 sương mù `g4_01`–`g4_03`, 3 ngược sáng `g4_04`–`g4_06`):**
    1. `g4_01`: Northern Vietnam highway in thick white early-morning fog; intercity coach bus with red taillights glowing ahead, white sedan in left lane, pedestrian in jacket walking on right roadside shoulder.
    2. `g4_02`: Hanoi Red River dike suburban road in dense winter morning fog; yellow-red city bus partially veiled in mist ahead, silver SUV in front, two pedestrians near foggy roadside bus stop on right.
    3. `g4_03`: Vietnamese misty mountain-foothill road in thick morning fog; blue-and-white bus and dark sedan driving ahead with headlights/taillights visible through mist; local pedestrian walking on right road edge.
    4. `g4_04`: Vietnamese urban boulevard at golden-hour sunset with harsh direct low-sun backlight glare and optical lens flare into windshield; silhouetted city bus and two cars ahead, pedestrian on right roadside in sun flare.
    5. `g4_05`: Straight Vietnamese suburban road at sunrise with intense golden sun glare directly ahead; white passenger bus and dark hatchback partially silhouetted, pedestrian walking on right shoulder casting long shadow.
    6. `g4_06`: Vietnamese street at dusk with strong oncoming high-beam headlight glare from car in opposite lane, green city bus ahead in right lane, pedestrian on right roadside washed out by glare.
  - **Nhóm G5 · Giờ tan tầm đông đúc (4 ảnh giữ lại: `g5_01.jpg`–`g5_04.webp`; loại 2 ảnh sai góc nhìn):**
    1. `g5_01`: Hanoi main avenue at 5 PM rush hour; yellow-and-red city bus on right lane, white sedan and black SUV ahead, motorbike commuters in helmets, three pedestrians near right crosswalk.
    2. `g5_02`: Ho Chi Minh City busy intersection at morning rush hour; green city bus turning ahead, three cars queued, motorbike riders on right, two pedestrians crossing at corner.
    3. `g5_03`: Busy Hanoi street at dusk rush hour (headlights/brake lights on); two city buses, four cars across lanes, motorbike riders, pedestrians along lit right sidewalk.
    4. `g5_04` *(gốc `g5_05`)*: Crowded Ho Chi Minh City arterial street at 5:30 PM rush hour under overcast sky; green-and-white bus in center lane, cars queued in traffic, motorbike riders on right, pedestrians stepping off curb.
    - *(2 ảnh đã loại trong nhóm G5: 1 ảnh đại lộ Đà Nẵng và 1 ảnh đường vành đai dưới đường sắt trên cao do AI chuyển sang góc quay trên cao như cầu vượt/CCTV thay vì góc nhìn dashcam trên ô tô.)*

- **Số ảnh sinh ra:** 27 &nbsp;&nbsp;&nbsp;&nbsp; **Số ảnh giữ lại:** 25 *(loại 2 ảnh nhóm G5 bị sai góc camera trên cao; phân bố giữ lại: G1 = 5, G2 = 5, G3 = 5, G4 = 6, G5 = 4 — đều đạt tối thiểu 4 ảnh/nhóm).*

- **Lỗi thường gặp ở ảnh AI:**
  1. **Trôi góc nhìn camera (POV drift):** Ở 2 ảnh bị loại thuộc nhóm G5, dù prompt ghi rõ `car dashcam photo from behind a windshield`, model vẫn sinh góc quay cao từ trên cầu vượt/tầng 2 nhìn xuống nóc xe. Ngoài ra ở `g5_02`, ảnh đang là góc dashcam nhưng góc kính trên phải lại tự vẽ thêm một cục camera hành trình treo kính.
  2. **Sai chính tả tiếng Việt & biển số giả trên biển hiệu/xe buýt:** Chữ trên đèn LED xe buýt và bảng hiệu hay bị biến dạng hoặc sai dấu (ví dụ `"TRẦN HỨNG BẠO"` ở `g1_01`, `"VỆT SHGN 9 CỦA NĂM"` và `"SỬA XE ĂN SÁNG"` ở `g1_05`, `"BUÁCH SẠN"` ở `g2_02`, `"YINCUN CENTER"` ở `g5_02`, `"227 HỒ CHÍ MINH CĨNG"` ở `g2_03`); biển số xe thường lặp các dãy số mẫu như `567.89`, `123.45`.
  3. **Bất hợp lý nhẹ về luật/hướng giao thông và ngữ cảnh:** Ở `g1_03`, xe buýt hướng quay đuôi khác với yêu cầu bước ra sau mũi xe; ở `g5_01`, ba ô tô ở làn trái và giữa cùng quay đầu ngược chiều tiến thẳng vào làn đối diện.
  4. **Dấu nhận diện nền tảng:** Các ảnh tải từ web Gemini có biểu tượng ngôi sao 4 cánh mờ nhỏ ở góc dưới phải (không che đối tượng giao thông nhưng có thể gây nhiễu nhẹ nếu không crop/lọc khi train quy mô lớn).

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Ảnh AI hơn ảnh CARLA ở:**
    - **Độ chân thực thị giác & giảm Domain Gap (đặc biệt bối cảnh Việt Nam):** Tái tạo sát thực tế nhà ống, ngõ hẹp, dây điện, xe buýt Hà Nội/TP.HCM/Đà Nẵng, dòng xe máy, vạch kẻ đường, quán ăn và trang phục người Việt — những thứ bản đồ phương Tây như CARLA Town03 hoàn toàn không có.
    - **Hiệu ứng thời tiết và ánh sáng vượt trội:** Mưa đêm có hạt mưa rơi rõ trong luồng đèn pha và phản xạ đèn đỏ/trắng sống động trên mặt đường ướt (`G2`), sương mù dày (`g4_01`–`g4_03`), ngược sáng hoàng hôn/bình minh và lóa đèn pha ngược chiều (`g4_04`–`g4_06`) chân thực hơn hẳn lô CARLA vốn không thấy hạt mưa.
    - **Đa dạng chủ thể và không bị lỗi va chạm vật lý thô bạo:** Người đi bộ đa dạng độ tuổi/giới tính/trang phục (trẻ em đeo cặp sách, người mặc áo mưa, người già, người đi xe máy) thay vì lặp duy nhất 1 model áo kaki, và không gặp lỗi xe buýt đâm xuyên cây hay bị cột hầm cắt đôi như CARLA.
  - **Ảnh AI kém ảnh CARLA ở:**
    - **Không có nhãn tự động (Ground Truth) đi kèm:** CARLA sinh sẵn miễn phí bounding box 2D, instance/semantic segmentation từng pixel và tỷ lệ `visibility` chính xác tuyệt đối; ngược lại ảnh AI bắt buộc phải tốn công gán nhãn thủ công hoặc chạy pre-label + rà soát lại (`ai_images/boxes.xml`) và không có mask/depth/LiDAR.
    - **Khó kiểm soát chính xác hình học, khoảng cách và chuỗi thời gian:** Trong CARLA có thể cố định chính xác cự ly xe buýt 10–12 m, góc FOV 90°, chiều cao camera 1,6 m và chụp chuỗi frame liên tiếp khi người bước ra; còn với AI rất khó ép chính xác góc camera (dễ bị trôi lên góc cao như 2 ảnh G5 bị loại) hay tạo chuỗi video/frame nhất quán.
    - **Vẫn tiềm ẩn lỗi ảo giác (hallucination):** Chữ biển hiệu vô nghĩa, hướng làn xe đôi chỗ chưa đúng luật, hoặc mật độ xe máy ở nền xa dễ bị dính bết gây khó khăn khi gán nhãn.

# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối có sương mỏng, mặt đường hơi bóng phản chiếu đèn nhưng không thấy hạt mưa rơi (chưa đạt mức mưa 42 của S-01). Xe buýt Fuso Rosa bị đặt chắn vuông góc 90° qua vạch vàng đôi giữa đường; bánh trước trông hơi lơ lửng, thiếu bóng tiếp đất tự nhiên. Người đi bộ mặc đồng phục kaki đi ngay chính diện phía trước thân xe (`vis=1.00`), không có xe con hay người nào khác xuất hiện dù kịch bản đặt tối đa 40 xe và 20 người (14 đối tượng trong metadata đều bị che khuất hoàn toàn).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, đúng lớp, không bỏ sót vật thấy được. Tuy nhiên gương chiếu hậu nhô dài bên phải làm bbox `bus #1` mở rộng dư nhiều vùng trống góc phải; phần lớn bbox `person #3` nằm lọt trong bbox `bus #1`.
- Cần cải thiện kịch bản: Đổi góc xoay xe buýt từ chắn vuông góc 90° sang đỗ sát lề hoặc rẽ nghiêng 20–45°, kiểm tra tiếp xúc vật lý bánh xe với mặt đường (`snap to ground`), tăng hiệu ứng hạt mưa/vũng nước và bổ sung xe/người trong tầm nhìn camera thay vì để trống.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi va chạm vật thể (clipping) rất nặng: thân và tán cây bên trái mọc xuyên thẳng qua thân sau xe buýt, bánh sau đè sát bó vỉa hè, còn đầu xe buýt sát tường chắn bê tông bên phải. Không thấy hạt mưa rơi, mặt đường chỉ bóng phản xạ. Vẫn lặp đúng model người mặc kaki đi sát đầu xe (`vis=1.00`) và không có xe con/người khác trong khung hình (39 vật trong metadata bị ẩn hoàn toàn).
- Nhận xét nhãn: Mask `bus #1` tách đúng phần tán lá và thân cây che trước xe nên `vis=0.94`, nhưng bbox vẫn bị gương chiếu hậu phải kéo rộng ra ngoài. `person #3` (`vis=1.00`) sát vật, đúng lớp. Nên loại bỏ cả ảnh này khỏi tập huấn luyện vì lỗi xuyên cây phi thực tế.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) và giới hạn bề rộng lòng đường tối thiểu khi spawn xe buýt để không đâm vào cây, vỉa hè hay tường chắn; thay đổi đa dạng model người đi bộ.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh ngã tư rộng buổi tối có cột đèn và ánh sáng hơi mờ do sương nhẹ, nhưng không thấy rõ mưa rơi như yêu cầu mưa 42. Xe buýt đặt vuông góc chắn ngang vạch vàng đôi giữa giao lộ; người đi bộ vẫn là cùng model kaki bước ngang mặt trước xe (`vis=1.00`), chưa tạo cảm giác bị xe buýt che khuất rồi mới ló ra. Giao lộ trống trơn, thiếu hẳn xe con phía trước và xe chạy tự do theo S-01.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chính xác, sát phần nhìn thấy (vẫn có khoảng trống nhỏ bên phải bbox xe buýt do gương chiếu hậu). Không có nhãn nhiễu kích thước nhỏ hay thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ xe chạy qua ngã tư và người đi bộ hai bên vỉa hè; bổ sung các frame mà người đi bộ chỉ mới ló 30–60% cơ thể từ mép đầu/đuôi xe buýt thay vì luôn ở chính diện.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Lặp lại đúng đoạn đường ở ảnh 02 (tường bê tông phải và hàng cây trên dải phân cách trái), chỉ lùi camera xa hơn. Đuôi xe buýt vẫn trèo lên vỉa hè phía sau thân cây; người đi bộ kaki đang đi trên vỉa hè cạnh bánh sau chứ chưa băng qua lòng đường. Điểm tích cực là có thêm 1 xe con đỏ sẫm (`car #16`) chạy ở nhánh đường bên phải. Vẫn không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.93`) bị thân cây và tán lá che mép trái nên bbox cắt gọn từ mép thân cây — đúng quy tắc bao phần nhìn thấy. `person #3` (`vis=1.00`) và `car #16` (`129×39 px`, `vis=1.00`) đều sát vật, rõ nét, nên giữ lại tất cả các nhãn này.
- Cần cải thiện kịch bản: Đặt khoảng cách tối thiểu giữa các vị trí lấy mẫu trên bản đồ Town03 để tránh lặp cảnh; không spawn xe buýt trèo lên vỉa hè/sau cây; dịch quỹ đạo người đi bộ ra lòng đường đúng kịch bản băng qua đường.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt nằm quá gần camera (chiếm 713×316 px, gần sát 10 m hoặc gần hơn so với mức 10–12 m), đầu xe bên phải đâm lồng trực tiếp vào chậu hoa đá trên vỉa hè, còn thân sau vắt ngang vạch vàng đôi. Người đi bộ vẫn là cùng model kaki đi trước thân xe (`vis=1.00`). Đường hơi bóng phản chiếu ánh đỏ yếu nhưng không thấy mưa rơi; bối cảnh xung quanh vắng xe.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box sát vật. Tuy nhiên `car #4` (`77×5 px`, chỉ 55 pixel nhìn thấy, `vis=0.012`) là một dải mỏng dính dưới gầm xe buýt, mắt thường hoàn toàn không thể nhận ra là ô tô — đây là nhãn nhiễu nghiêm trọng cần lọc bỏ.
- Cần cải thiện kịch bản: Cố định/kiểm tra lại cự ly camera–xe buýt 10–12 m và bật collision check để tránh đâm vào tiểu cảnh vỉa hè; thêm bộ lọc hậu xử lý loại bỏ nhãn có `visibility < 0.15` hoặc cạnh nhỏ `< 15–20 px`.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khúc cua ban đêm có tường bê tông trái và hàng rào nhà dân bên phải; xe buýt đặt vuông góc với đầu xe dí sát hàng rào phải, đèn pha rọi thẳng vào vỉa hè rất phi thực tế. Người đi bộ kaki đi ngang phía trước xe (`vis=1.00`). Mặt đường hơi ẩm bóng ở mép trái nhưng không thấy mưa rơi; hoàn toàn không có ô tô hay người đi bộ nào khác xuất hiện (10 vật bị ẩn).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chính xác, ôm sát phần nhìn thấy; gương chiếu hậu bên phải tiếp tục tạo phần trống góc phải của bbox `bus #1`. Không có vật bị bỏ sót hay nhãn rác.
- Cần cải thiện kịch bản: Đặt xe buýt đi theo hướng làn đường hoặc rẽ hợp lý thay vì chĩa đầu vuông góc vào hàng rào; bổ sung xe chạy cùng/ngược chiều ở đoạn cua và tăng mật độ hạt mưa để đúng kịch bản S-01.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường hai chiều có dải phân cách bê tông rộng bên trái; phần đuôi xe buýt chồm hẳn qua dải phân cách trong khi đầu xe sát cửa tòa nhà gạch đỏ bên phải. Điểm cộng là có 1 ô tô xanh đậm (`car #12`) đang chạy bên làn trái và có ánh đèn hậu đỏ phản chiếu dưới gầm xe buýt từ một xe bị khuất phía sau. Tuy nhiên vẫn không thấy hạt mưa rơi và lặp đúng model người mặc kaki.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`207×71 px`, `vis=0.94`, cắt gọn mép trái ảnh) đều sát vật, đúng lớp và nên giữ. Riêng `car #7` (`82×18 px`, `vis=0.183`) chỉ lộ phần gầm nhỏ dưới bụng xe buýt, rất khó nhận diện là ô tô nếu không xem overlay nên cần lọc bỏ để tránh gây nhiễu.
- Cần cải thiện kịch bản: Không đặt xe buýt đè qua dải phân cách; áp ngưỡng lọc nhãn cho các vật bị che nặng chỉ lộ gầm (`min_visible >= 0.20` hoặc chiều cao tối thiểu 20 px); tăng hiệu ứng mưa và đa dạng ngoại hình người đi bộ.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Sai hoàn toàn bối cảnh ngoài trời của S-01 vì ảnh chụp bên trong hầm chui kín (trần bê tông, cột trụ lớn bên trái, tường gạch men trắng bên phải) nên không thể có trời chập tối hay mưa rơi, dù sàn hầm lại bóng loáng như đọng vũng nước. Xe buýt bị nhét vuông góc kẹt cứng giữa cột hầm và tường gạch, đèn pha rọi thẳng tường ở cự ly cực gần — bất khả thi về vật lý. Người đi bộ kaki đứng ngay trong hầm trước đuôi xe.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask/box sát vật. Tuy nhiên `car #2` (`38×9 px`, 185 px, `vis=0.031`) chỉ là khe nhỏ xíu lấp ló dưới đuôi xe buýt sau chân người đi bộ (gần như chỉ thấy quầng đèn đỏ hắt lên cột hầm) → bắt buộc lọc bỏ. Toàn ảnh cũng nên loại khỏi lô S-01 vì sai bối cảnh.
- Cần cải thiện kịch bản: Loại bỏ toàn bộ waypoint nằm trong hầm chui hoặc khu vực có mái che khỏi danh sách điểm spawn của kịch bản đêm mưa ngoài trời; áp bộ lọc loại bỏ nhãn `vis < 0.15` và chiều cao `< 15–20 px`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước khu nhà trắng có dàn nóng điều hòa; xe buýt đặt vuông góc sát vỉa hè phải với đầu xe chĩa thẳng vào vỉa hè/nhà dân, không có xe con hay người đi bộ nào khác xuất hiện (6 vật ẩn). Mặt đường chỉ hơi bóng nhẹ, không thấy hạt mưa rơi. Người đi bộ vẫn là cùng model kaki bước ngang mặt trước xe (`vis=1.00`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box sát vật, đúng lớp, không có nhãn nhiễu nhỏ hay thiếu nhãn. Gương chiếu hậu bên phải tiếp tục làm rộng bbox `bus #1` thêm một khoảng trống.
- Cần cải thiện kịch bản: Xoay hướng xe buýt song song hoặc xiên nhẹ theo chiều đường (như đang dừng trả khách), thêm 2–4 xe/người ở nền xa để đạt mật độ, thay đổi trang phục/tư thế người đi bộ và tăng rõ hạt mưa.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư, bánh trước xe buýt lao hẳn lên bãi cỏ lề đường và đèn pha rọi thẳng vào cỏ/nhà dân bên phải — thiếu thực tế. Mặt đường khá mờ và khô, hầu như không thấy dấu hiệu mưa 42 hay sương 12. Người đi bộ kaki đi trước bánh sau, phần đầu tối màu hơi chìm vào dải đen trên thân xe; hoàn toàn vắng phương tiện khác (chỉ có 3 vật ẩn).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, đúng lớp, không có nhãn nhiễu nhỏ. Ca tương phản thấp giữa đầu người và dải đen thân xe khá hữu ích cho huấn luyện nếu khắc phục được lỗi xe lao lên bãi cỏ.
- Cần cải thiện kịch bản: Ràng buộc xe buýt nằm gọn trong biên làn đường (`lane boundary`) thay vì tràn ra bãi cỏ; tăng độ ướt mặt đường và hạt mưa rơi; bổ sung xe lưu thông trên đoạn đường cong và đổi model người đi bộ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường rộng sát tường gạch đỏ và dải cỏ bên phải; xe buýt đặt vuông góc vắt ngang đường từ vạch vàng đôi sát tới mép cỏ phải. Mặt đường ở tiền cảnh lộ rõ lỗi lặp ô vuông texture (tiling artifact) thiếu chân thực; không thấy hạt mưa rơi. Vẫn cùng 1 người mặc kaki đi giữa thân xe (`vis=1.00`), hoàn toàn vắng xe cộ và người khác (chỉ còn 1 vật ẩn trong cả metadata).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box chính xác, sát vật, không sót đối tượng hay xuất hiện nhãn rác nhỏ. Gương chiếu hậu phải tiếp tục làm bbox `bus #1` dư nền trống bên phải.
- Cần cải thiện kịch bản: Giảm góc xoay xe buýt cho tự nhiên, cải thiện vật liệu/độ nhám mặt đường ướt để che lỗi lặp ô vuông, tăng hạt mưa và bổ sung xe cộ/người đi bộ để đạt gần mật độ yêu cầu của S-01.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt nằm khá sát camera (rộng 680 px) chắn vuông góc qua vạch vàng đôi trước tòa chung cư màu be; bánh trước bên phải trông hơi lún/bẹt vào mặt đường. Người đi bộ kaki đi ngay trước bánh sau, phần đầu tối màu lẫn vào mảng logo đen chữ CARLA. Chỉ lờ mờ vài vệt rất nhạt khó nhận ra là mưa; không có xe con hay người nào khác thấy được dù có tới 34 đối tượng bị che khuất trong metadata.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật, đúng lớp, không có nhãn rác nhỏ. Việc phần đầu `person #3` trùng nền tối của xe buýt tạo độ khó tốt cho detector, đáng giữ nếu cải thiện vị trí xe.
- Cần cải thiện kịch bản: Đảm bảo khoảng cách camera–xe buýt ổn định 10–12 m và kiểm tra độ cao trục bánh để bánh trước không lún đường; thêm xe đang tiến tới từ hai bên và tăng hiệu ứng mưa/ánh đèn phản chiếu.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tiếp tục lặp lại hành lang tường bê tông phải và dải phân cách trái (giống ảnh 02 và 04). Đầu xe buýt dí sát tường bê tông làm đèn pha tạo một đốm sáng tròn chói gắt trên tường, trong khi đuôi xe hơi vươn ra mép dải phân cách trái. Ở làn bên trái phía sau đuôi xe buýt có một đầu xe con lấp ló bật đèn pha (`car #17`). Vẫn không thấy hạt mưa rơi và lặp cùng model người mặc kaki.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. `car #2` (`80×6 px`, 144 px, `vis=0.028`) chỉ là vệt mảnh dưới gầm sau xe buýt, không thể nhận diện → bắt buộc lọc bỏ. Riêng `car #17` (`23×29 px`, `vis=0.265`) nằm sát mép đuôi xe buýt nhưng vẫn thấy rõ phần đầu xe và đèn pha sáng → là ca giáp ranh bị che nhiều, có thể giữ làm mẫu khó (occluded) hoặc lọc nếu đặt ngưỡng `min_visible >= 0.30`.
- Cần cải thiện kịch bản: Tránh lấy mẫu lặp lại trên cùng đoạn hành lang tường bê tông, không để đầu xe buýt chĩa thẳng vào tường, áp bộ lọc loại bỏ các nhãn khe gầm (`height < 15–20 px`, `vis < 0.15`) và đa dạng hóa người đi bộ.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Gần như trùng khớp bối cảnh với ảnh 04 (cùng đoạn tường bê tông phải, vỉa hè trái và thậm chí cùng chiếc xe thể thao đỏ sẫm `car #14` đang chạy trên nhánh đường bên phải), chỉ dịch camera lên trước một đoạn nên cây xanh bên trái ra ngoài khung hình. Đuôi xe buýt vẫn chồm lên vỉa hè trái; người đi bộ kaki bước giữa lòng đường trước thân xe (`vis=1.00`); không thấy rõ hạt mưa rơi.
- Nhận xét nhãn: Cả ba đối tượng `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`181×59 px`, `vis=0.97`, cắt gọn ở mép phải khung hình) đều có mask và box chính xác, sát vật, đáng giữ lại. Không có nhãn rác nhỏ bị lộ gầm.
- Cần cải thiện kịch bản: Khử trùng lặp vị trí/khung hình gần nhau (tránh sinh liên tiếp các ảnh giống hệt nhau như ảnh 04 và 14); sửa lỗi đuôi xe buýt đè vỉa hè; tăng hiệu ứng mưa rơi và đa dạng hóa người đi bộ/loại xe.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lần thứ 5 lặp lại cùng đoạn hành lang tường bê tông phải và dải phân cách trái (sau ảnh 02, 04, 13, 14). Bánh sau xe buýt bị lún/cắt bẹt trực tiếp vào mép dải phân cách bê tông bên trái, còn đầu xe dí sát tường bên phải. Người đi bộ kaki đi sát ngay trước bánh trước xe buýt (`vis=1.00`). Dù metadata ghi nhận 41 đối tượng bị che khuất, khung hình thực tế hoàn toàn vắng xe cộ khác và không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box sát phần nhìn thấy, không có nhãn rác nhỏ. Tuy nhiên vì lỗi bánh sau lún dải phân cách và trùng lặp bối cảnh quá nhiều, ảnh ít giá trị bổ sung cho tập dữ liệu.
- Cần cải thiện kịch bản: Đa dạng hóa tuyến đường/bản đồ lấy mẫu (không dồn nhiều frame vào một hành lang hẹp), bật kiểm tra va chạm với dải phân cách/vỉa hè và đưa thêm xe/người vào vùng nhìn thấy của camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đoạn đường dân cư hai làn có ghế đá và thùng rác bên vỉa hè phải. Xe buýt đặt vuông góc chắn trọn hai làn, đuôi chồm qua vỉa hè trái còn đầu sát ngay vỉa hè phải. Điểm cộng hiếm hoi: có thêm người đi bộ thứ hai (`person #7`, nữ mặc áo croptop xanh đứng trên vỉa hè phải), nhưng trang phục mùa hè và tư thế đứng cứng đơ trông không hợp bối cảnh "đêm mưa". Đường khá khô, gần như không thấy mưa rơi và không có ô tô nào khác (chỉ 4 vật ẩn).
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`53×187 px`, `vis=1.00`) đều có mask và box rất sát vật, đúng lớp, đáng giữ. Lưu ý góc trên phải bbox `bus #1` (do gương chiếu hậu) hơi giao nhẹ với góc trên trái bbox `person #7`.
- Cần cải thiện kịch bản: Đặt xe buýt đúng làn thay vì chắn kín hai vỉa hè; chọn trang phục người đi bộ phù hợp thời tiết mưa tối (áo khoác, ô/áo mưa) và cho họ di chuyển tự nhiên hơn; bổ sung thêm ô tô lưu thông và hiệu ứng mưa rõ rệt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Lặp lại đoạn đường sát tường gạch đỏ giống ảnh 11 (nhìn xa bên trái thấy cầu vượt sắt), xe buýt đặt gần camera (rộng 656 px) chắn vuông góc vạch vàng đôi, đầu xe sát lề cỏ và tường gạch phải. Mặt đường lộ rõ ô vuông texture và không có hạt mưa rơi. Vẫn cùng 1 người mặc kaki đi ngay trước bánh sau (`vis=1.00`); toàn cảnh vắng bóng phương tiện khác (chỉ có 1 vật ẩn trong metadata).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chính xác, sát vật, không có vật bị bỏ sót hay nhãn rác nhỏ.
- Cần cải thiện kịch bản: Tăng khoảng cách giữa các điểm chụp để tránh trùng lặp với ảnh 11; giữ cự ly xe buýt 10–12 m và xoay góc hợp lý hơn; bổ sung mật độ xe/người trong khung hình và bật hạt mưa rõ hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt nằm rất sát camera (rộng 726×292 px — lớn nhất trong cả lô 30 ảnh), chắn ngang đoạn đường hẹp với đuôi xe trèo qua vỉa hè trái và đầu xe dí sát hàng rào trắng/bụi cây bên phải. Người đi bộ kaki bước ngang trước thân xe (`vis=1.00`). Mặt đường hơi bóng mờ, không thấy hạt mưa rơi; dù có 26 vật ẩn trong metadata nhưng khung hình không thấy chiếc ô tô hay người nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box sát vật, đúng lớp, không có nhãn nhiễu nhỏ.
- Cần cải thiện kịch bản: Kiểm soát khoảng cách camera–xe buýt đúng dải 10–12 m (tránh quá sát gây bít toàn bộ tầm nhìn nền), chọn đường đủ rộng để xe không lấn vỉa hè/hàng rào, bổ sung hạt mưa và xe xung quanh.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Một trong số ít khung hình có vị trí đặt xe buýt sạch lỗi va chạm: xe nằm trên giao lộ rộng có đèn tín hiệu (đèn đỏ trên cột và đèn xanh nhìn xuyên qua kính xe), không đâm vào tường hay vỉa hè, tuy vẫn dừng chắn vuông góc qua vạch vàng đôi. Mặt đường bên phải có vũng nước phản chiếu khá rõ, nhưng vẫn thiếu hạt mưa rơi. Người đi bộ kaki đứng/đi trước xe (`vis=1.00`), giao lộ hoàn toàn vắng xe cộ khác (chỉ 4 vật ẩn).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box rất sát vật, đúng lớp, sạch lỗi nhãn nhiễu. Đây là một trong những nền ảnh tốt nhất trong lô nếu bổ sung thêm mật độ giao thông.
- Cần cải thiện kịch bản: Giữ loại bối cảnh giao lộ rộng như ảnh này nhưng thêm xe dừng đèn đỏ/xe đi ngang, thêm hiệu ứng hạt mưa rơi và đa dạng hóa người đi bộ (thêm ca người mới ló ra từ phía sau xe buýt).

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường chạy dưới cầu vượt sắt trên cao; đầu xe buýt bên phải đâm sát/lồng gần cột trụ bê tông to của cầu vượt, trong khi bánh sau hơi hở bóng trên vạch vàng đôi. Do có cầu vượt che phía trên nên việc mặt đường ngay dưới gầm lại bóng ướt đồng đều và không thấy mưa rơi càng làm sai lệch kịch bản đêm mưa ngoài trời. Người đi bộ kaki đi trước bánh trước (`vis=1.00`), không có xe cộ hay người nào khác (14 vật ẩn).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật, đúng lớp (gương chiếu hậu phải nằm ngay trước nền cột bê tông). Tuy nhiên lỗi đâm sát cột trụ làm giảm độ chân thực của ảnh.
- Cần cải thiện kịch bản: Bật collision check để không đặt xe buýt chạm cột trụ cầu vượt, tránh/giảm lấy mẫu dưới kết cấu có mái che cho kịch bản mưa, và bổ sung thêm xe lưu thông phía xa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ rộng phía trước cầu vượt sắt; xe buýt đặt vuông góc qua vạch vàng đôi nhưng không đâm vào vật cản cứng. Điểm cộng rõ rệt: có 1 xe con tối màu bật đèn pha (`car #4`) đang tiến tới và bị đuôi xe buýt che mất gần một nửa — rất sát tinh thần kịch bản che khuất giao thông. Tuy vậy vẫn không thấy hạt mưa rơi và vẫn lặp model người đi bộ kaki (`vis=1.00`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`129×77 px`, `vis=0.58`) đều sát vật, đúng lớp, rất đáng giữ (đặc biệt `car #4` là mẫu che khuất một phần rất tốt). Ngược lại, `car #2` (`6×2 px`, diện tích 12 px², chỉ 9 pixel thấy được, `vis=0.001`) là chấm siêu nhỏ gần bánh sau xe buýt/đầu gối người đi bộ → bắt buộc lọc bỏ.
- Cần cải thiện kịch bản: Áp bộ lọc diện tích tối thiểu (`min_area_px2`) và `min_visible` để loại hoàn toàn các chấm nhãn kiểu `car #2`; tăng hiệu ứng mưa rơi, đa dạng hóa người đi bộ và tạo thêm tình huống người bị che khuất tương tự `car #4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại một khung hình sai bối cảnh nằm hoàn toàn bên trong hầm chui kín (giống ảnh 08): cột trụ bê tông lớn bên trái che mất phần đuôi xe buýt, tường gạch men trắng bên phải có đèn tuýp trần, hoàn toàn không có trời đêm hay mưa rơi như kịch bản S-01. Xe buýt đặt vuông góc chắn ngang hai làn trong hầm chui hẹp — phi thực tế. Người đi bộ kaki đi trước bánh trước (`vis=1.00`), vắng các xe khác (19 vật ẩn).
- Nhận xét nhãn: Mask `bus #1` cắt sát theo mép cột hầm bên trái nên `vis=0.86` (tỷ lệ tính đúng), `person #3` (`vis=1.00`) sát vật. Không có nhãn rác nhỏ, nhưng toàn bộ ảnh không đạt bối cảnh ngoài trời của S-01 nên cần loại khỏi tập này.
- Cần cải thiện kịch bản: Lọc bỏ các đường hầm/đoạn có mái che khỏi vùng spawn của kịch bản S-01; nếu muốn có tập dữ liệu trong hầm thì tách thành kịch bản riêng với xe buýt chạy thuận chiều làn hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường hai làn chạy sát gầm cầu vượt sắt (cùng khu vực với ảnh 20); lỗi va chạm rõ rệt khi bánh trước xe buýt bị lún/cắt bẹt hẳn vào vỉa hè bên phải, còn đuôi xe chồm qua vỉa hè trái sát ghế gỗ. Mặt đường bóng loáng phản chiếu nhưng không thấy hạt mưa rơi. Người đi bộ kaki đi giữa đường trước thân xe (`vis=1.00`); hoàn toàn vắng xe cộ khác (chỉ 1 vật ẩn).
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) chính xác, sát vật, không có nhãn rác hay thiếu nhãn. Tuy nhiên lỗi bánh xe chìm vào vỉa hè khiến ảnh trông rất giả.
- Cần cải thiện kịch bản: Chỉ đặt xe buýt trên đoạn đường đủ rộng và bật collision/curb check để bánh xe không lún vào vỉa hè; bổ sung hạt mưa, thêm xe lưu thông và thay đổi model người đi bộ.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Ảnh lỗi nặng nhất trong cả lô: nằm trong hầm chui kín (sai kịch bản mưa đêm ngoài trời) và một cột trụ bê tông khổng lồ của hầm chui đâm xuyên cắt đôi thân xe buýt! Bên cạnh đó, ánh sáng chỗ cột trụ cực tối khiến người đi bộ kaki đứng sát cột gần như tàng hình bằng mắt thường trong ảnh RGB. Hoàn toàn không có xe khác (1 vật ẩn).
- Nhận xét nhãn: Mask `bus #1` tách làm hai mảnh hai bên cột hầm (`vis=0.66`), dẫn đến 1 bbox lớn bao trùm luôn cả cột bê tông khổng lồ ở giữa — rất dễ gây nhiễu đặc trưng khi huấn luyện detector. `person #3` (`vis=1.00`) có mask sát hình nhưng gần như đen kịt không phân biệt được với bóng cột. Cần loại bỏ hoàn toàn ảnh này.
- Cần cải thiện kịch bản: Loại bỏ toàn bộ waypoint trong hầm chui, bật kiểm tra va chạm nghiêm ngặt với vật thể tĩnh (cột, tường) trước khi chụp frame và kiểm soát ngưỡng chiếu sáng tối thiểu cho chủ thể người đi bộ.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Bối cảnh vạch kẻ sang đường (crosswalk) ban đêm khá thực tế: đường nhựa tối bóng phản xạ đèn pha, xe buýt nằm gọn trên mặt đường không va vào tường/cột, và có 1 xe con màu đỏ bật đèn pha sáng (`car #6`) ló ra sau đầu xe buýt bên phải. Tuy nhiên khung hình khá tối (người đi bộ kaki gần như chìm vào bóng tối cạnh thân xe), vẫn không thấy hạt mưa rơi và người đi bộ vẫn đứng trước xe chứ chưa ló ra từ sau xe.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`57×36 px`, `vis=0.46`) đều sát vật và đáng giữ (`car #6` là ca che khuất một phần rất tốt). Tuy nhiên `car #2` (`3×3 px`, 7 pixel thấy được, `vis=0.002`) chỉ là một chấm siêu nhỏ cạnh bánh sau xe buýt, hoàn toàn vô nghĩa → bắt buộc lọc bỏ.
- Cần cải thiện kịch bản: Bật bộ lọc loại bỏ nhãn cực nhỏ/che khuất nặng (`area < 400 px²` hoặc `vis < 0.15`); tăng nhẹ đèn đường/đèn xe để người đi bộ ở vạch sang đường không quá tối; bổ sung hạt mưa rơi và đa dạng hóa người đi bộ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Tiếp tục lặp đoạn đường dưới cầu vượt sắt (cùng tuyến với ảnh 20 và 23); bánh trước xe buýt chạm/hơi lún vào bó vỉa hè bên phải ngay trước nhà dân, bánh sau hơi hở bóng trên vạch vàng đôi, mặt đường lộ rõ ô vuông texture và không có hạt mưa rơi. Người đi bộ kaki bước giữa đường (`vis=1.00`); xa tít phía sau bên trái dưới gầm cầu có 1 chấm xe rất nhỏ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật. Điểm cực kỳ đáng chú ý là `car #4` (`9×4 px`, 27 pixel, `vis=1.000`): dù không hề bị che khuất (`vis=1.00`) nhưng vì ở quá xa nên chỉ lớn 9×4 px, mắt thường không thể nhận ra là ô tô → cần lọc bỏ bằng ngưỡng diện tích tối thiểu (`min_area_px2`), chứng minh chỉ lọc theo `visibility` là không đủ.
- Cần cải thiện kịch bản: Kết hợp đồng thời hai ngưỡng lọc nhãn (`min_area_px2 >= 400` và `min_visible >= 0.15–0.20`); tránh lặp đoạn dưới cầu vượt sắt, sửa tiếp xúc bánh xe–vỉa hè và tăng hiệu ứng mưa rơi.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Khu vực đường dốc lối vào/ra hầm chui bị bao hai bên bởi tường chắn bê tông cao; bức tường tối bên trái che mất khoảng 20% đuôi xe buýt còn đầu xe dí sát tường bên phải. Ánh sáng cực tối khiến người đi bộ kaki đứng sát mép tường trái gần như hòa tan hoàn toàn vào bóng tối, rất khó nhận diện bằng mắt thường. Mặt đường ướt bóng nhưng không thấy hạt mưa rơi và vắng hoàn toàn xe khác (12 vật ẩn).
- Nhận xét nhãn: Mask `bus #1` cắt sát mép tường trái (`vis=0.80`), đúng phần thấy được. `person #3` (`vis=1.00`) có mask và box đúng vị trí nhưng độ tương phản với nền quá thấp (gần như đen hoàn toàn), nếu đưa vào train mà không cân bằng chiếu sáng sẽ dễ khiến model học nhầm nền tối.
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường dốc cửa hầm hẹp có tường chắn kín hai bên; điều chỉnh độ phơi sáng/đèn pha xe ego để chiếu sáng vùng người đi bộ khi trời tối (`mặt trời -8°`) và thêm hạt mưa rõ rệt.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại tuyến phố trước chung cư màu be giống ảnh 12; xe buýt đặt vuông góc qua vạch vàng đôi, bánh trước hơi lún bẹt mặt đường còn bánh sau trông hơi hở. Điểm cộng: có thêm người đi bộ thứ hai (`person #29`, nam mặc áo kẻ ca-rô đứng quay lưng trên vỉa hè phải — là 1 trong chỉ 2 ảnh có >1 người). Tuy nhiên vẫn không có ô tô nào khác thấy được (35 vật ẩn), không thấy hạt mưa rơi và người chính vẫn là cùng model kaki.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`40×92 px`, `vis=1.00`) đều có mask và box sát vật, đúng lớp, không có nhãn nhiễu nhỏ — toàn bộ 3 nhãn đều đáng giữ.
- Cần cải thiện kịch bản: Tránh lặp cùng góc phố với ảnh 12, kiểm tra độ tiếp đất của bánh xe, tăng số lượng người đi bộ đa dạng tương tự `person #29` nhưng cho di chuyển chủ động hơn, thêm ô tô lưu thông và hiệu ứng mưa rõ hơn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đèn tín hiệu và dải phân cách bên trái; xe buýt đặt vuông góc sát mép vỉa hè phải, phần đầu và gương chiếu hậu gần như chạm thẳng vào cột đèn tín hiệu màu trắng. Đường hơi ẩm phản sáng nhẹ nhưng không thấy hạt mưa rơi. Người đi bộ vẫn là cùng model kaki đi trước bánh sau (`vis=1.00`); toàn giao lộ trống trơn, không thấy ô tô hay người đi bộ nào khác (10 vật ẩn).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box chính xác, sát vật, không có nhãn rác hay thiếu nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn giữa xe buýt với cột đèn/vỉa hè, xoay góc xe buýt tự nhiên hơn khi qua giao lộ, bổ sung xe cộ chờ đèn đỏ/lưu thông và tăng hiệu ứng mưa rơi.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lần thứ 6 lặp lại đúng hành lang tường bê tông phải và dải phân cách trái (sau ảnh 02, 04, 13, 14, 15 — bố cục gần như giống hệt ảnh 13). Đầu xe buýt dí sát tường bê tông tạo vệt sáng tròn chói gắt, đuôi xe chạm sát mép vỉa hè trái. Người đi bộ kaki bước trước thân xe (`vis=1.00`); hoàn toàn không thấy hạt mưa rơi và vắng phương tiện lưu thông nhìn thấy rõ (34 vật bị che khuất).
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) sát vật. Tuy nhiên `car #2` (`81×11 px`, 428 px, `vis=0.094`) chỉ lộ mép dưới 2 bánh xe và khe gầm dưới đuôi xe buýt, mắt thường gần như không thể nhận ra là ô tô → cần lọc bỏ để tránh gây nhiễu cho mô hình.
- Cần cải thiện kịch bản: Loại bỏ trùng lặp vị trí trên đoạn tường bê tông hẹp này, đặt xe buýt theo chiều đường hợp lý hơn, áp ngưỡng lọc nhãn `min_visible >= 0.15–0.20` và chiều cao tối thiểu 20 px, đồng thời tăng rõ hiệu ứng mưa rơi.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt vuông góc 90° thiếu kiểm tra va chạm và sai bối cảnh:** Cả 30/30 ảnh đều đặt duy nhất một mẫu xe buýt Mitsubishi Fuso Rosa đứng chắn ngang vuông góc giữa đường, gây hàng loạt lỗi phi vật lý như đâm xuyên thân cây (ảnh 02), đè bồn hoa (ảnh 05), lao lên bãi cỏ (ảnh 10), bánh xe lún vỉa hè/dải phân cách (ảnh 02, 07, 15, 23) hoặc lơ lửng (ảnh 01, 20, 26), đâm sát tường/cột (ảnh 06, 13, 15, 20, 27, 29, 30), và nghiêm trọng nhất là **chui vào hầm chui kín** (ảnh 08, 22, 24 và cửa hầm 27), thậm chí bị cột bê tông cắt đôi thân xe (ảnh 24).
  2. **Sai lệch lớn so với kịch bản `S-01` về thời tiết, mật độ và đa dạng tài sản:** Dù cấu hình đặt *mưa 42, tối đa 40 xe, 20 người*, thực tế hầu như **không thấy hạt mưa rơi** ở cả 30 ảnh (chỉ có mặt đường hơi bóng, nhiều ảnh khá khô); **18/30 ảnh** chỉ thấy đúng `1 bus + 1 person` trong khi tới 457 đối tượng bị che hoàn toàn (`bbox_xywh: null`); chỉ có 2/30 ảnh có người thứ hai (ảnh 16, 28) và 6 ảnh có ô tô thật sự nhìn rõ (ảnh 04, 07, 13, 14, 21, 25). Toàn bộ 30/30 ảnh lặp đúng **1 model người đi bộ mặc đồ kaki** và lặp nhiều địa điểm (hành lang tường bê tông xuất hiện 6 lần: 02, 04, 13, 14, 15, 30; hầm chui/cửa hầm 4 lần; gầm cầu vượt 3 lần).
  3. **Tỷ lệ nhãn nhiễu (visibility cực thấp hoặc quá nhỏ) cao ở lớp `car`:** Trong 14 nhãn `car` hiển thị ở `objects.json`, có tới **8/14 nhãn (57%) không thể nhận diện bằng mắt thường** và cần lọc bỏ — gồm 7 khe gầm xe thò ra dưới bụng xe buýt với `vis` từ `0.001` đến `0.183` và chiều cao 2–18 px (ảnh 05, 07, 08, 13, 21, 25, 30), cùng 1 xe ở quá xa dù `vis=1.00` nhưng chỉ lớn `9×4 px` (ảnh 26). Ngoài ra gương chiếu hậu nhô dài của xe buýt luôn làm bbox `bus #1` dư nền trống bên phải.

- Tình huống còn thiếu:
  - **Ca người đi bộ bị xe buýt che khuất một phần / mới ló ra từ điểm mù:** Cả 30/30 ảnh `person #3` đều đi ngay mặt trước xe với `vis=0.999–1.000`, hoàn toàn chưa có frame nào người đi bộ mới ló 20–70% cơ thể từ đầu/đuôi xe buýt — vốn là mục tiêu cốt lõi nhất của kịch bản nguy hiểm `S-01`.
  - **Đa dạng nhóm người dễ bị tổn thương & trang phục mưa:** Thiếu trẻ em, người cao tuổi, nhóm nhiều người băng qua đường, người mặc áo mưa/cầm ô hoặc đi xe đạp/xe máy.
  - **Đa dạng bối cảnh giao thông thực tế (đặc biệt bối cảnh Việt Nam):** Chỉ có 1 bản đồ phương Tây (`Town03`), 1 mẫu xe buýt, 1 góc đặt xe duy nhất; thiếu hoàn toàn ngõ hẹp, giờ tan tầm đông đúc, sương mù dày, ngược sáng đèn pha/mặt trời thấp, mưa lớn có vệt mưa và nước bắn rõ rệt.

- Đề xuất kịch bản cho lần chạy sau:
  - **Không gian & vị trí spawn:** Mở rộng thêm bản đồ (Town01, Town02, Town05, Town10HD), **loại trừ toàn bộ waypoint trong hầm chui/dưới cầu vượt**, yêu cầu khoảng cách tối thiểu giữa các vị trí chụp (≥ 40–50 m) để chống lặp cảnh, và bật **collision + lane-boundary check** để xe buýt không đâm cây/cột/tường hay leo vỉa hè.
  - **Tư thế xe buýt & kịch bản che khuất:** Đổi góc xe buýt thành đỗ song song/xiên 10–35° sát lề hoặc đang rẽ qua giao lộ thay vì chắn 90° giữa đường; thêm chuỗi nhiều frame liên tiếp khi người đi bộ bước từ sau đầu/đuôi xe buýt ra (tạo phân bố `visibility` của `person` trải đều trong khoảng 0.25–1.00); đa dạng hóa mẫu xe buýt và ≥ 10–15 blueprint người đi bộ (bao gồm trẻ em, trang phục sáng/tối, áo mưa).
  - **Thời tiết & ánh sáng:** Tăng `precipitation` lên 70–90 kèm `precipitation_deposits` 60–80, thêm hiệu ứng hạt mưa trước ống kính/đèn pha xe ego để thấy rõ mưa đêm; tinh chỉnh `sun_altitude_angle` linh hoạt (từ -4° đến -15° và thêm ca ngược sáng/sương dày `fog_density` 40–70); đảm bảo đủ đèn đường/đèn pha để người đi bộ không bị chìm đen như ảnh 24, 27.
  - **Mật độ & hậu xử lý nhãn:** Spawn chủ động 3–8 xe và 3–6 người nằm trực tiếp trong góc nhìn FOV 90° của camera thay vì spawn ngẫu nhiên khắp bản đồ; áp dụng bộ lọc hậu xử lý kết hợp cả hai ngưỡng (`min_area_px2 >= 400`, cạnh nhỏ `>= 15–20 px` và `min_visible >= 0.20` cho `car`/`person`) để loại bỏ sạch các nhãn khe gầm xe như `car #2/#4/#7` trước khi xuất tập huấn luyện.

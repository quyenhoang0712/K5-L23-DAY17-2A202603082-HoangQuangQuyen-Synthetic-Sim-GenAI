# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Đánh giá dựa trên 30 ảnh overlay RGB + mask/box, các giá trị trong [objects.json](../labels_carla/objects.json) và kiểm tra trực tiếp RGB gốc của ảnh 01, 24. Các ảnh RGB còn lại cần đối chiếu lần cuối trước khi nộp, đặc biệt với khả năng thiếu nhãn hoặc độ chân thực. Không dùng nhãn cũ v1.json. Các quyết định ignore/giữ dưới đây là đề xuất cho tập huấn luyện, không sửa nhãn mô phỏng gốc. Visibility là tỷ lệ pixel nhìn thấy theo nhãn, không phải độ sáng hay độ dễ nhận dạng.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- **Hiện trạng:** Đường đô thị có vạch vàng kép, nhà nhiều tầng bên trái và mặt đường có vùng phản sáng. Bus chắn ngang hai làn, người chính ở nửa phải thân xe, nhìn rõ toàn thân. Đúng bố cục S-01 nhưng mưa rơi không rõ và không thấy car có nhãn.
- **Nhận xét nhãn:** Bus #1 (579×242 px, vis 98,6%) và person #3 (42×128 px, 100%) có box bao sát giới hạn mask trên overlay; phần gương làm box bus rộng hơn thân xe là hợp lý. Các car bbox null không tạo box. Giữ hai nhãn.
- **Cần cải thiện kịch bản:** Giữ ca cơ sở; tăng precipitation từ 42 lên 65, thêm ca người ló ra từ đầu hoặc đuôi bus với visibility mục tiêu 30–70%.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- **Hiện trạng:** Đường cạnh tường đá, cây phía trái che góc trên bus; đèn đường tạo vùng sáng trên mặt đường. Người gần đầu bus bên phải hiện đầy đủ. Xe nằm ngang khá sát vỉa hè, cần kiểm tra vị trí bánh xe so với lề.
- **Nhận xét nhãn:** Bus #1 (659×271 px, 93,8%): mask loại phần lá cây che, box vẫn bao phần thấy được. Person #3 (48×145 px, 100%) sát hình người; không có box car. Giữ cả hai.
- **Cần cải thiện kịch bản:** Dời bus về phần đường hợp lệ, cách mép vỉa hè 0,3–0,8 m trong biến thể bus đỗ; thêm 2–3 car trong vùng camera và thử mưa 60.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- **Hiện trạng:** Khu vực giao lộ rộng có nhiều cột đèn, nền trời tối, mặt đường phản sáng nhẹ. Bus chắn ngang, người ở gần vạch vàng giữa đường. Cảnh ít giao thông, không thấy người thứ hai.
- **Nhận xét nhãn:** Bus #1 (569×240 px, 98,7%) và person #3 (40×120 px, 99,9%) được tô mask rõ, box ôm giới hạn đối tượng. Không có car nhìn thấy theo nhãn. Giữ cả hai.
- **Cần cải thiện kịch bản:** Thêm biến thể giao lộ có 3–5 xe xuất hiện trong FOV, điều khiển đèn tín hiệu và người băng qua theo nhiều hướng; thử góc bus 45–75° so với hướng ego.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- **Hiện trạng:** Đường có cây sát vỉa hè trái, tường đá bên phải. Thân cây và tán lá che một phần đuôi bus; người đứng/đi ở vùng trái thân xe, car ở đường bên phải. Cảnh phù hợp phần che tầm nhìn, mưa rơi khó quan sát.
- **Nhận xét nhãn:** Bus #1 (533×230 px, 92,6%) có mask tránh cây; person #3 (44×123 px, 100%) và car #16 (129×39 px, 100%) có box riêng, car đủ kích thước. Giữ ba nhãn.
- **Cần cải thiện kịch bản:** Dịch đường đi người lại gần mép cây theo các offset 0,5–1,5 m để tạo ca che người; thêm chuỗi frame từ bị che đến lộ hoàn toàn, kiểm tra va chạm lề.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- **Hiện trạng:** Bus rất lớn, nằm sát mép trái ảnh, phía phải có vỉa hè lát gạch và chậu hoa. Người giữa ảnh nhìn rõ; car sau bus chỉ lộ một dải mỏng. Bố cục chặn đường rõ nhưng không đa dạng phương tiện.
- **Nhận xét nhãn:** Bus #1 (713×316 px, 98,7%) và person #3 (46×156 px, 99,9%) có mask và box hợp lý. Car #4 (77×5 px, 55 pixel, 1,2%) quá mỏng để nhận dạng tin cậy; giữ metadata gốc, đề xuất ignore trong tập train chính.
- **Cần cải thiện kịch bản:** Thử tăng khoảng cách bus lên 14–18 m, đổi yaw khoảng ±15° quanh góc hiện tại; đặt car sau bus lệch 1–2 m để thu được nhiều mức visibility.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- **Hiện trạng:** Đường cong, tường dài bên trái và nhà mái đỏ bên phải. Bus vẫn chắn ngang bất kể đường cong, người ở nửa phải, đường hơi bóng nhưng không thấy mưa rõ. Không có car có box.
- **Nhận xét nhãn:** Bus #1 (628×255 px, 98,5%) bao cả gương và bánh; person #3 (44×138 px, 100%) ôm hình người. Không có dấu hiệu sai lớp trên overlay. Giữ hai nhãn.
- **Cần cải thiện kịch bản:** Đặt bus theo hướng tiếp tuyến của làn ở đoạn cong thay vì luôn ngang camera; thử các góc 30°, 60°, 90°, thêm xe đang đi theo đường cong.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- **Hiện trạng:** Đường cạnh tòa nhà gạch đỏ, đèn giao thông phía xa. Bus giữa ảnh, người trước thân xe, một car ở mép trái và car khác lộ dưới gầm bus. Có phản sáng đỏ trên đường.
- **Nhận xét nhãn:** Bus #1 (554×228 px, 98,6%) và person #3 (38×119 px, 100%) hợp lý. Car #12 (207×71 px, 93,5%) chạm biên x=0, giữ box phần thấy. Car #7 (82×18 px, 18,3%) bị che mạnh, nên đưa nhóm difficult/ignore tùy tiêu chí train.
- **Cần cải thiện kịch bản:** Giữ tình huống truncation, thay vị trí car #12 theo offset 0,5–2 m; thu thêm frame car #7 lộ 20–80%, đồng thời đa dạng hướng bus.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- **Hiện trạng:** Đường hầm có cột lớn bên trái, tường gạch trắng và đèn trần sáng, mặt đường phản chiếu mạnh. Bus chắn ngang, người phía trái còn rõ; chỉ một mẩu car gần gầm/đuôi xe. Không thể dùng ảnh trong hầm để xác nhận mưa ngoài trời.
- **Nhận xét nhãn:** Bus #1 (606×260 px, 98,6%) và person #3 (49×138 px, 100%) có box sát mask. Car #2 (38×9 px, 3,1%, 185 pixel) quá nhỏ và bị che, đề xuất ignore.
- **Cần cải thiện kịch bản:** Tách kịch bản hầm thành biến thể riêng; giảm/tăng cường độ đèn tương đối 30%, đặt người đi ra từ cạnh cột, thêm frame cửa hầm với chuyển tiếp ánh sáng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- **Hiện trạng:** Đường đô thị cạnh mặt tiền nhà trắng có nhiều cửa sổ, ánh sáng chiếu mạnh lên mặt tường. Người gần phía phải bus và không bị che; không thấy car có nhãn. Mưa rơi không rõ dù có vùng đường bóng.
- **Nhận xét nhãn:** Bus #1 (614×275 px, 98,8%) và person #3 (43×133 px, 100%) có mask và box sát phần thấy; giữ. Không thể kết luận thiếu nhãn chỉ từ các instance bbox null.
- **Cần cải thiện kịch bản:** Thử sun altitude −12° và giảm độ sáng đèn tại khu vực này; thêm car có đèn pha và người mặc áo tối/sáng để đa dạng độ tương phản.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- **Hiện trạng:** Đường cong khu dân cư với nhà thấp, bãi cỏ và cây tối hai bên. Bus chắn ngang ở khúc cong, người ở phía bánh sau. Cảnh tương đối vắng và hiệu ứng ướt yếu hơn cảnh hầm.
- **Nhận xét nhãn:** Bus #1 (604×255 px, 98%) và person #3 (45×129 px, 100%) được tách mask; box ôm giới hạn thấy được. Giữ hai nhãn.
- **Cần cải thiện kịch bản:** Cho bus dừng theo làn tại khúc cong, sinh khoảng cách 8–20 m; tăng precipitation lên 60 và thử wetness 60–90 để làm rõ mặt đường ẩm.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- **Hiện trạng:** Đường rộng có tường gạch, cột đèn và cây phía phải; có các vùng phản sáng trên mặt đường. Bus và người ở giữa, đường phía trước vắng. Chỉ có hai đối tượng hiện rõ theo nhãn.
- **Nhận xét nhãn:** Bus #1 (544×239 px, 98,9%) và person #3 (38×115 px, 100%) có box, mask hợp lý; giữ. Một car không có box nên không tính là car nhìn thấy.
- **Cần cải thiện kịch bản:** Tạo biến thể có car đi ngược chiều, 2–4 người đứng gần lề; thay fog_density từ 12 lên 25 để tăng độ khó nhận dạng nền xa.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- **Hiện trạng:** Đường đô thị cạnh nhà nhiều tầng và cửa cuốn. Bus chiếm phần lớn ảnh và gần mép trái, người gần bánh sau. Đường có phản sáng nhẹ nhưng mật độ giao thông nhìn thấy thấp.
- **Nhận xét nhãn:** Bus #1 (680×302 px, 97,8%) và person #3 (52×146 px, 100%) đủ lớn và sát mask; giữ. Không có car box dù metadata chứa nhiều actor.
- **Cần cải thiện kịch bản:** Đưa bus xa hơn 14–18 m hoặc lệch tâm 1 m, ép một car xuất hiện phía phải trong FOV; thay blueprint bus và người để giảm lặp hình.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- **Hiện trạng:** Đường cạnh tường đá bên phải, đèn chiếu sáng mạnh lên tường và mặt đường. Người trước bus ở nửa phải; hai phần car rất nhỏ xuất hiện cạnh trái và dưới bus.
- **Nhận xét nhãn:** Bus #1 (533×216 px, 98,9%) và person #3 (36×113 px, 100%) giữ. Car #2 (80×6 px, 2,8%) nên ignore. Car #17 (23×29 px, 26,5%) có phần thấy nhỏ nhưng có hình, giữ dạng difficult sau khi đối chiếu RGB; không mở rộng box vào vùng bị che.
- **Cần cải thiện kịch bản:** Dịch bus và car theo các offset ngang 0,5–2 m; thử ca hai car đồng thời lộ 30–70%, thêm người tại vùng sáng/tối để đo độ tương phản.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- **Hiện trạng:** Đường cạnh tường đá, đèn đường phía trái và vùng sáng trên tường phải. Người gần bánh sau bus, car xuất hiện rõ ở mép phải nhưng bị cắt bởi biên ảnh.
- **Nhận xét nhãn:** Bus #1 (615×263 px, 98,7%) và person #3 (48×140 px, 100%) giữ. Car #14 (181×59 px, 96,8%) có box chạm mép phải x+w=960; mask phần thấy hợp lý, giữ dưới dạng truncation.
- **Cần cải thiện kịch bản:** Bổ sung các frame car đi từ ngoài biên vào trung tâm, giữ 3 mức truncation; thử FOV 80°, 90°, 100° để đa dạng góc nhìn, không đổi chuẩn gốc khi so sánh.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- **Hiện trạng:** Đường hẹp cạnh tường đá và vỉa hè trái; người ở gần đầu bus bên phải. Bus có vẻ chiếm cả phần lề, mặt đường phản sáng. Nhiều actor trong metadata nhưng không có car hiện box.
- **Nhận xét nhãn:** Bus #1 (564×230 px, 98,1%) và person #3 (38×122 px, 99,9%) có mask rõ, box sát; giữ. Không suy ra mật độ toàn bản đồ từ số box.
- **Cần cải thiện kịch bản:** Kiểm tra waypoint và va chạm lề khi spawn bus; tạo biến thể bus đỗ dọc lề, người ló ra từ đầu bus với visibility 20–60%, thêm car trong vùng nhìn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- **Hiện trạng:** Khu dân cư có ghế, cây bụi và vỉa hè phải; một người băng qua ở đầu bus, người thứ hai đứng ở phía phải gần camera. Cảnh có đa dạng người hơn đa số lô.
- **Nhận xét nhãn:** Bus #1 (629×271 px, 97,8%), person #3 (48×145 px, 99,9%) và person #7 (53×187 px, 100%) được phân biệt bằng mask/ID. Box giao nhau với box bus không tự động là lỗi vì mask tách vật. Giữ ba nhãn.
- **Cần cải thiện kịch bản:** Tạo đường đi cắt nhau cho hai người với khoảng cách an toàn; thay độ lệch ngang 0,5–1,5 m, thử thêm người bị bus che một phần và trang phục khác nhau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- **Hiện trạng:** Đường rộng có tường gạch phía phải, kết cấu cầu/khu công nghiệp phía trái. Bus chắn ngang và khá lớn, người gần đuôi xe, đường có vùng phản sáng. Chỉ có hai đối tượng có box.
- **Nhận xét nhãn:** Bus #1 (656×298 px, 98,4%) và person #3 (53×148 px, 100%) có box/mask rõ. Giữ hai nhãn; car bbox null không xuất nhãn huấn luyện 2D.
- **Cần cải thiện kịch bản:** Thay khoảng cách ego–bus 8, 12, 18 m và các loại bus; thêm car ở phía đối diện để cân bằng lớp, thử người chạy thay vì chỉ đi bộ.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- **Hiện trạng:** Đường cạnh hàng rào trắng và cây xanh, bus rất lớn, người gần giữa/phải. Có vạch mũi tên trên mặt đường và vùng sáng phản chiếu phía trước. Không thấy rõ hạt mưa.
- **Nhận xét nhãn:** Bus #1 (726×292 px, 98,6%) và person #3 (52×163 px, 100%) là nhãn lớn, rõ; giữ. Box bus rộng do có gương và toàn thân.
- **Cần cải thiện kịch bản:** Giảm tỷ lệ bus chiếm khung bằng khoảng cách 15–20 m; tăng mưa 65 và fog_density 25, thu thêm cảnh người ở xa với box nhỏ hơn nhưng vẫn nhận dạng được.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- **Hiện trạng:** Giao lộ có nhiều đèn đỏ và dãy nhà, mặt đường tối hơn ở bên phải. Người nhìn nghiêng, dáng rất hẹp trước bus; không có car hiện box dù đang ở giao lộ.
- **Nhận xét nhãn:** Bus #1 (582×237 px, 98,8%) giữ. Person #3 (27×126 px, 100%) có box hẹp nhưng mask vẫn thấy dáng người; không nới box chỉ vì tỷ lệ hình khác các ảnh khác.
- **Cần cải thiện kịch bản:** Tạo giao thông theo pha đèn đỏ/xanh, thêm 3–5 car nhìn thấy; thay hướng đi người 0°, 45°, 90° tương đối với camera để đa dạng silhouette.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- **Hiện trạng:** Đường dưới kết cấu cầu, có dầm phía trên và cột bên phải, ánh đèn tạo vùng sáng trên đường. Người ở nửa phải bus, chưa bị cột che. Mưa khó xác nhận do có mái che.
- **Nhận xét nhãn:** Bus #1 (594×258 px, 98,6%) và person #3 (41×128 px, 100%) có box/mask phù hợp, giữ. Không có car box.
- **Cần cải thiện kịch bản:** Tách cảnh dưới cầu và ngoài trời; điều chỉnh vị trí người sát mép cột để thu các mức visibility 25%, 50%, 75%, 100%; thêm car ngoài vùng bóng.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- **Hiện trạng:** Giao lộ cạnh cầu, có car bật đèn xuất hiện bên trái và bị bus che một phần. Người đi ở nửa trái bus; mặt đường có vệt sáng mạnh. Một car khác chỉ còn điểm rất nhỏ gần gầm.
- **Nhận xét nhãn:** Bus #1 (687×271 px, 98,5%), person #3 (54×154 px, 100%) giữ. Car #4 (129×77 px, 58%) là ca che khuất có ích, giữ. Car #2 (6×2 px, 9 pixel, 0,1%) nên ignore.
- **Cần cải thiện kịch bản:** Giữ biến thể đèn pha/ngược sáng, thay khoảng cách car #4 sau bus 2–6 m; cho car #2 dần lộ ở các frame liên tiếp, tránh chỉ sinh điểm pixel.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- **Hiện trạng:** Trong hầm, cột lớn trái che đuôi bus và ánh sáng bên phải mạnh hơn. Người đứng/đi ở nửa phải, nhìn đủ toàn thân. Tình huống có che bus nhưng chưa có che người.
- **Nhận xét nhãn:** Bus #1 (552×249 px, 86,2%) có mask bị cắt theo biên cột, không tô cột; person #3 (44×137 px, 100%) giữ. Box bus có nền trống do hình che, không nhất thiết sai.
- **Cần cải thiện kịch bản:** Dịch điểm xuất phát người về gần cột 0,5–2 m; thu chuỗi frame bị che rồi ló ra. Thử giảm đèn hầm và kiểm tra lại vị trí xe trên làn.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- **Hiện trạng:** Dưới kết cấu cầu có dầm vàng, ghế/cây bên trái và cửa kính bên phải. Bus chắn ngang gần hết đường; người ở giữa, ánh sáng khá mạnh. Không có car box.
- **Nhận xét nhãn:** Bus #1 (683×282 px, 98,4%) và person #3 (49×153 px, 100%) có mask/box rõ, giữ; phần kính và thân xe thuộc cùng instance bus.
- **Cần cải thiện kịch bản:** Thay góc bus 30–60° trong biến thể xe rẽ, thêm 2–3 car phía xa và người mặc áo tối; thu thêm cảnh ngoài cầu để đánh giá mưa trực tiếp.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- **Hiện trạng:** Hầm tối, cột ở giữa ảnh chia bus thành hai phần nhìn thấy. RGB gốc cho thấy người rất tối trước nền cột, không phải mất hoàn toàn; đây là ca khó do tương phản thấp. Không xác nhận được mưa trong hầm.
- **Nhận xét nhãn:** Bus #1 (628×274 px, 66%) có một box bao hai vùng mask tách bởi cột, đúng quy tắc một vật một box. Person #3 (53×150 px, 100%) tuy đủ visibility hình học nhưng khó thấy trên RGB, nên giữ ở nhóm difficult.
- **Cần cải thiện kịch bản:** Giữ ca này riêng; kiểm tra giao nhau hình học giữa actor và cột khi spawn, thêm người đi ngang mép cột theo nhiều giai đoạn; thay mức chiếu sáng ±30%.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- **Hiện trạng:** Giao lộ có vạch qua đường, nền tối và hơi mờ; bus chắn ngang trước vạch, người ở gần phía phải. Có car lộ một phần bên phải và điểm nhỏ gần bánh sau.
- **Nhận xét nhãn:** Bus #1 (547×248 px, 98,7%) và person #3 (33×117 px, 100%) giữ. Car #6 (57×36 px, 45,7%) có phần nhìn thấy hữu ích, giữ dạng occluded. Car #2 (3×3 px, 7 pixel, 0,2%) ignore khi train.
- **Cần cải thiện kịch bản:** Đặt lộ trình người đi trên vạch qua đường, cho bus dừng trước vạch trong một biến thể; tăng fog_density từ 12 lên 30 và thu các mức che car khác nhau.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- **Hiện trạng:** Đường dưới cầu dài, nhiều cột và vùng phản sáng; bus lớn về phía phải, người ở giữa. Một car rất xa nằm bên trái ở vùng đường thu nhỏ theo phối cảnh.
- **Nhận xét nhãn:** Bus #1 (654×279 px, 98,7%) và person #3 (48×146 px, 100%) giữ. Car #4 vis 100% nhưng chỉ 9×4 px, 27 pixel: không bị che theo metadata nhưng quá nhỏ, nên ignore trong train chính.
- **Cần cải thiện kịch bản:** Sinh car ở khoảng cách 15, 25, 40 m và kiểm tra kích thước pixel; giữ một tập ca xa riêng; thêm tình huống car tiến gần trong chuỗi frame.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- **Hiện trạng:** Vật cản/tường lớn tối phía trái che phần đuôi bus; tường bên phải có ánh đèn, đường tối và phản sáng. Người đứng/đi gần biên vật cản nhưng hình học vẫn thấy đầy đủ.
- **Nhận xét nhãn:** Bus #1 (492×243 px, 79,7%) có box bắt đầu tại mép che x=342; mask không cần bao vùng mất. Person #3 (29×131 px, 100%) hẹp và tối, giữ ca khó; không coi vis=1 là đảm bảo dễ nhận dạng.
- **Cần cải thiện kịch bản:** Thu thêm frame người dịch ngang qua mép vật cản từ bị che đến lộ; thử các mức ánh sáng và kiểm tra waypoint để tránh đặt bus xuyên tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- **Hiện trạng:** Đường đô thị cạnh tòa nhà nhiều tầng; người chính ở đầu bus bên phải, người thứ hai ở vỉa hè sát mép phải ảnh. Ánh sáng mặt đường khá rõ, không thấy car có box.
- **Nhận xét nhãn:** Bus #1 (670×274 px, 98%) và person #3 (53×152 px, 100%) giữ. Person #29 (40×92 px, 99,9%) có mask riêng ở bên phải; đủ kích thước, giữ.
- **Cần cải thiện kịch bản:** Cho người thứ hai bắt đầu từ vỉa hè rồi băng qua ở các thời điểm khác nhau; thêm người ở sau bus và 2–3 car trong FOV để đa dạng tương tác.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- **Hiện trạng:** Giao lộ có cột đèn và tín hiệu giao thông; bus hơi lệch phải, người gần bánh sau ở trung tâm. Mặt đường có mảng phản sáng nhưng không thấy rõ mưa, giao thông thưa.
- **Nhận xét nhãn:** Bus #1 (598×245 px, 98,2%) và person #3 (40×131 px, 100%) có mask/box phù hợp; giữ. Không có car box.
- **Cần cải thiện kịch bản:** Tạo các biến thể bus đang rẽ hoặc dừng ở góc giao lộ, thay pha đèn tín hiệu, cho xe con đi qua và tăng precipitation lên 60.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- **Hiện trạng:** Đường cạnh tường đá bên phải với điểm sáng mạnh; bus lệch phải, người trước phần đầu xe. Car chỉ lộ một dải dưới phần đuôi bus. Bố cục tương tự các cảnh tường đá trước đó.
- **Nhận xét nhãn:** Bus #1 (539×226 px, 98,5%) và person #3 (38×117 px, 100%) giữ. Car #2 (81×11 px, 9,4%, 428 pixel) bị che mạnh, chiều cao nhỏ; đề xuất ignore hoặc nhóm difficult, không vẽ phần khuất.
- **Cần cải thiện kịch bản:** Đa dạng vị trí trên bản đồ, dịch car 1–3 m để lộ nhiều hơn; thử thêm người khuất sau bus và đổi góc bus/distance trong lần sinh tiếp theo.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:** (1) Thiếu occlusion người: 30/30 person #3 có visibility 99,9–100%; chỉ ảnh 16 và 28 có thêm người có box, không có người thứ hai bị che một phần có box trong 30 ảnh. (2) Giao thông nhìn thấy thấp: 20/30 ảnh không có car box, dù metadata có nhiều actor bbox null; tổng cộng 30 bus, 32 person, 14 car có box. Trong 14 car, 8 có ít nhất một cạnh dưới 20 px (mốc tham khảo để đề xuất ignore, không phải sửa nhãn CARLA). (3) Bố cục và ngoại hình lặp: bus cùng kiểu dáng, phần lớn nằm ngang đường; người chính thường ở trước thân bus và nhìn rõ. Bầu trời tối, nhiều mặt đường phản sáng, nhưng hiệu ứng mưa đang rơi không rõ; trong hầm/dưới cầu không thể xác nhận mưa trực tiếp.
- **Tình huống còn thiếu:** người xuất hiện bất ngờ từ sau đầu/đuôi bus, che một phần hoặc hoàn toàn rồi ló ra; đa dạng người, trang phục, tư thế, hướng đi; bus dừng đúng làn, bus rẽ, xe khác đi qua nhiều hơn; mưa lớn, nước bắn, ánh đèn pha/ngược sáng, các mức sương mù; ca vật thể nhỏ và truncation có thể nhận dạng. Cần giữ riêng các cảnh hầm có ánh sáng thấp (ảnh 24, 27) vì visibility hình học cao không bảo đảm người nhìn rõ trên RGB.
- **Đề xuất kịch bản cho lần chạy sau:** giữ S-01 gốc làm baseline (Town03, seed 1729, sun altitude −8°, precipitation 42, cloudiness 66, fog 12, FOV 90°), sau đó sinh các biến thể với seed khác; bus ở 8–20 m và góc tương đối 30–90°, thêm biến thể đỗ song song lề; kiểm tra spawn/waypoint, va chạm lề và công trình. Tăng mưa lên 65/85, wetness 60–90, fog 25/40 và sun altitude −12° trong các lô riêng; bố trí 3–5 car và 2–4 người thực sự xuất hiện trong FOV khi thiết kế cảnh đông. Lấy chuỗi frame sao cho visibility người trải qua các mức 0%, 1–25%, 25–50%, 50–75%, 75–100%; giữ nhãn phần thấy, không sinh box cho bbox null. Ưu tiên box đủ kích thước; đánh dấu difficult/ignore cho ca quá nhỏ hoặc quá che thay vì xóa dữ liệu gốc. Đối chiếu ảnh RGB, overlay và mask trước khi release.

**Giới hạn:** Từ ảnh 2D không xác nhận được khoảng cách bus chính xác 10–12 m, mật độ toàn bản đồ, thông số thời tiết thực tế, quỹ đạo hay va chạm 3D. Các giá trị đề xuất là thiết kế thí nghiệm cho lần chạy tiếp theo, chưa được chạy kiểm chứng. Không khẳng định box/mask pixel-perfect hoặc không thiếu nhãn khi chưa kiểm tra từng RGB và mask gốc.

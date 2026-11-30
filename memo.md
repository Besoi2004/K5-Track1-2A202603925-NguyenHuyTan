# Memo Teardown — **Tripo AI**

**Họ tên:** Nguyễn Huy Tấn

**Mã học viên:** 2A202603925

**Vì sao chọn sản phẩm này:** Em là người đang tìm hiểu về lập trình game. Khi tự làm game, em thấy phần tốn thời gian nhất không hẳn là viết code mà là làm asset: một model 3D cho game phải qua nhiều bước như dựng hình, làm texture, chỉnh lưới rồi mới đưa được vào engine. Với người mới, việc này có thể mất vài ngày cho một vật thể. Tripo AI giúp em tạo model 3D từ một câu mô tả hoặc một tấm ảnh chỉ trong vài giây đến vài phút. Tripo cũng có **DCC Bridge** để gửi model thẳng sang **Blender** và **Unity** (và cả Godot, Maya, ZBrush), nên em không phải xuất file rồi nhập lại thủ công. **[Nguồn](https://www.tripo3d.ai/blog/tripo-dcc-bridge-guide-hub)**

Em chọn Tripo cho bài này vì AI là phần lõi của sản phẩm: bỏ model tạo 3D đi thì gần như không còn gì. Điểm đáng phân tích là Tripo **tự làm model nền**, trong khi các hãng lớn như Tencent hay Microsoft cũng đã mở mã nguồn model 3D miễn phí. Vì vậy câu hỏi "khi model mạnh lên, Tripo còn đứng ở đâu?" rất đáng đào: lợi thế của Tripo nằm ở chính model, hay ở quy trình và các kết nối với công cụ mà người làm game dùng hằng ngày?


**§1. Timeline các nước đi lớn**

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 03/2024 | VAST (công ty đứng sau Tripo) cùng Stability AI công bố **TripoSR**, model biến một ảnh thành vật thể 3D trong chưa tới 1 giây, mở mã nguồn theo giấy phép MIT. | VAST mới thành lập năm 2023. Các cách tạo 3D từ ảnh lúc đó thường mất nhiều phút. Stability AI đang mở rộng từ ảnh sang 3D và cần một đối tác chuyên về 3D. | Tripo có được tiếng tăm và chỗ đứng trong giới developer nhờ đứng tên chung với Stability AI, đồng thời cho thấy Tripo **tự làm model nền** chứ không đi thuê model của hãng khác. | **[Nguồn](https://stability.ai/news/triposr-3d-generation)**, **[Nguồn](https://github.com/VAST-AI-Research/TripoSR)** |
| 09/2024 | Ra mắt **Tripo 2.0** trên web và API: tạo model 3D từ chữ hoặc ảnh trong khoảng 10 giây, tự gán vật liệu PBR, xuất được file GLB. | Thị trường text/image-to-3D bắt đầu có nhiều đối thủ (Meshy, Rodin). Điểm yếu chung là mesh và texture chưa dùng được ngay trong game engine. | Từ một bản demo nghiên cứu, Tripo trở thành **công cụ có thể đưa vào quy trình làm game**. Việc mở API còn mở thêm một nhóm khách mới là developer. | **[Nguồn](https://cgworld.jp/flashnews/202409-Tripo20.html)** |
| 05–06/2025 | Ra mắt **Tripo Studio**, một bàn làm việc 3D trọn gói: tạo model, chia bộ phận, chỉnh texture, gắn xương (dựa trên dự án mã nguồn mở UniRig của VAST). | Model tạo 3D từ ảnh dần trở nên phổ biến, các hãng lớn cũng tung model 3D mã nguồn mở (Tencent Hunyuan3D, Microsoft TRELLIS). *Giả định: cần bổ sung link cho bối cảnh này.* | **Đổi hướng** từ bán "kết quả của model" sang bán **quy trình**: người dùng làm hết các bước trong Tripo, không chỉ tạo model rồi mang sang phần mềm khác. | **[Nguồn](https://cgworld.jp/flashnews/01-202506-Tripo-Studio.html)** |
| 08/2025 | Công bố **Tripo 3.0**, gồm chế độ chi tiết "Ultra", tạo model từ bản phác thảo, tự gắn xương, Magic Brush 2.0. Model này chạy bên trong Tripo Studio và qua API. | Tripo Studio vừa ra mắt và cần một model mạnh hơn để giữ người dùng. Đối thủ là các model 3D của Tencent và Google. | Model và quy trình **ghép vào nhau**: model mới được tung ra qua chính bàn làm việc của Tripo, không chỉ qua API riêng lẻ. | **[Nguồn](https://www.businesswire.com/news/home/20250820723593/en/Tripo-the-Frontrunner-of-3D-AI-Boom-Supercharges-New-Era-in-Content-Creation-with-3.0-Upgrade)**, **[Nguồn](https://cgworld.jp/flashnews/01-202509-Tripo3beta.html)** |
| 09/2026 | Gọi vốn vòng B và B+ khoảng **3 tỷ NDT (~446 triệu USD)** do Matrix Partners China dẫn đầu, kèm bản xem trước **Tripo P2.0** tạo trực tiếp lưới quad (quad topology). | Năm 2026 VAST gọi vốn liên tục nhiều vòng. Họa sĩ 3D chuyên nghiệp vẫn chê mesh do AI tạo ra khó chỉnh sửa. | Tripo nhắm tới **nhóm khách chuyên nghiệp** (studio game, phim): lưới quad là định dạng họa sĩ dùng hằng ngày. Số vốn lớn giúp Tripo tiếp tục cuộc đua tự làm model. | **[Nguồn](https://www.voxelmatters.com/tripo-ai-raises-3-billion-yuan-in-series-b-and-series-b-funding/)**, **[Nguồn](https://digitalproduction.com/2026/09/29/tripo-p2-0-put-quad-mesh-generation-to-the-test/)** |
| 11/2026 | Giới thiệu **Tripo H3.5** tại hội chợ Formnext (17/11), rồi mở bản **Preview** trên Tripo Studio bản quốc tế (25/11). Tripo quảng bá H3.5 là model tạo ra file "in 3D được và đưa vào quy trình làm game được ngay", đi kèm công cụ kiểm tra khả năng in, tự sửa lỗi và agent Polipop nối thẳng với phần mềm slicer của máy in 3D. Trong thời gian preview, người dùng tạo model miễn phí, muốn xuất file thì phải trả phí. | Chỉ hai tháng sau P2.0. Tripo chọn ra mắt ở Formnext, hội chợ lớn của ngành in 3D, chứ không phải ở một sự kiện về game. Kết quả "thắng trong test mù" là số liệu do Tripo tự công bố, chưa có bên độc lập nào kiểm chứng. | Tripo **mở sang nhóm khách mới là người in 3D**, và lần đầu kéo quy trình ra khỏi màn hình tới tận máy in. Cách thu tiền cũng rõ hơn: tạo model thì miễn phí, xuất file mới phải trả tiền. | **[Nguồn](https://3dprinting.com/news/tripo-ai-previews-h3-5-print-ready-model-and-polipop-print-agent-at-formnext/)**, **[Nguồn](https://x.com/tripoai/status/2125605442772517083)**, **[Nguồn](https://freshweights.com/launch/tripo-h3-5-preview-high-fidelity-3d-generation-aimed-at-print-ready/)** |

**Vì sao chọn những mốc này:** Các mốc cho thấy Tripo đi từ một **model nghiên cứu mở** (TripoSR), sang **công cụ có API** (2.0), rồi sang **bàn làm việc ôm cả quy trình** (Studio, 3.0), tiếp đến nhắm tới **người làm 3D chuyên nghiệp** (P2.0), và mới nhất là mở rộng sang **in 3D** (H3.5). Mỗi bước lại thêm một lớp bọc quanh model, phòng trường hợp chính model bị đối thủ đuổi kịp.


**§2. JTBD và bốn lực**

**Nhóm người dùng chính:** dev game indie hoặc người mới học làm game, làm một mình hoặc trong nhóm nhỏ, không có họa sĩ 3D riêng, thường dùng Unity, Godot hoặc Blender.

**JTBD chính:** "Khi đang dựng prototype game một mình và cần nhiều vật thể 3D (nhân vật, đồ vật, cảnh), tôi muốn có model đưa được vào engine trong vài phút, để kiểm thử gameplay và cho người khác xem ý tưởng mà không phải thuê họa sĩ hay mất nhiều ngày tự dựng."

**Trước đây người dùng làm bằng cách nào:**
- Tự dựng trong Blender: học lâu và mất nhiều giờ cho một vật thể.
- Mua hoặc tải asset có sẵn trên Unity Asset Store, Sketchfab: nhanh nhưng khó tìm đúng phong cách, và game nào cũng giống game nào.
- Dùng khối hộp, khối cầu làm hình tạm, thay bằng model thật sau.
- Thuê họa sĩ 3D freelance: chất lượng tốt nhưng tốn tiền và phải chờ.

| Lực | Câu hỏi | Với Tripo AI |
|---|---|---|
| **Đẩy** | Cách cũ có điều gì phiền? | Tự dựng thì chậm và cần kỹ năng người mới chưa có. Asset có sẵn thì khó khớp phong cách game. Thuê họa sĩ thì vượt ngân sách của dev indie. *(giả định, từ trải nghiệm cá nhân)* |
| **Kéo** | Sản phẩm hút người dùng ở điểm nào? | Tạo model từ chữ hoặc ảnh trong vài giây, có sẵn texture PBR **[Nguồn](https://cgworld.jp/flashnews/202409-Tripo20.html)**. Studio có thêm bước tự gắn xương. DCC Bridge gửi model thẳng sang Unity, Blender, Godot **[Nguồn](https://www.tripo3d.ai/blog/tripo-dcc-bridge-guide-hub)**. Có gói miễn phí để thử trước khi trả tiền **[Nguồn](https://tripo3d.ai/pricing)**. |
| **Thói quen** | Điều gì giữ người dùng ở cách cũ? | Người đã quen Blender tin vào model tự tay dựng vì kiểm soát được từng chi tiết. Kho asset đã mua sẵn vẫn dùng được. Với prototype, nhiều người thấy khối hộp tạm là đủ. |
| **Nỗi lo** | Người dùng lo gì khi đổi sang sản phẩm này? | **Lưới (topology) xấu**: review trên G2 nói model khó dùng cho animation nếu không sửa lưới **[Nguồn](https://www.g2.com/products/tripo-studio/reviews)**. **Tiền và quyền xuất file**: nhiều review 1–2 sao trên Trustpilot phàn nàn đã trả credit nhưng không xuất được model nếu không mua gói thuê bao **[Nguồn](https://www.trustpilot.com/review/tripo3d.ai?page=7)**. **Bản quyền thương mại**: chính các bài viết của Tripo nói khác nhau về việc model từ gói miễn phí có được bán trong game hay không **[Nguồn](https://www.tripo3d.ai/blog/commercial-use-ai-3d-models)**. |

**Lực mạnh nhất:** **Lực kéo** mạnh nhất ở giai đoạn prototype, vì với dev indie, rút việc làm asset từ vài ngày xuống vài phút là lợi ích lớn và thấy được ngay, còn khi chỉ dựng prototype thì lưới xấu không quá quan trọng. Nhưng khi game bước sang giai đoạn làm sản phẩm thật, **nỗi lo** về lưới, quyền xuất file và bản quyền trở thành lực chặn chính. Đây cũng là lý do Tripo ra P2.0 (lưới quad) và H3.5 (file dùng được ngay) ở §1.


**§3. Wrapper hay moat**

**Ai đóng vai "hãng model" trong bài này?** Tripo tự làm model 3D, nên không đứng trên model của hãng khác theo nghĩa hẹp. Vì vậy, trong bài này em coi "hãng model" là các bên lớn có thể làm thay phần lõi của Tripo: **Tencent** (Hunyuan3D 2.0, mở mã nguồn từ 01/2025 **[Nguồn](https://github.com/Tencent/Hunyuan3D-2)**) và **Microsoft** (TRELLIS và TRELLIS.2, mở mã nguồn theo giấy phép MIT **[Nguồn](https://github.com/microsoft/TRELLIS)**, **[Nguồn](https://microsoft.github.io/TRELLIS.2)**). Câu "model ngày mai" vì thế được hiểu là: *nếu model 3D mã nguồn mở miễn phí làm tốt ngang Tripo, lớp nào của Tripo còn giúp khách hơn?*

**Bậc 1–3 · Bóc lớp, thử "model ngày mai", thử "chép trong 6 tháng"**

| Lớp | Có? | Bằng chứng | Model ngày mai (bù model yếu / bền + vì sao) | Chép trong 6 tháng (chỉ lớp bền) |
|---|---|---|---|---|
| **Model nền** | Có, tự làm | Dòng model TripoSR → 2.0 → 3.0 → P2.0 → H3.5 ở §1, đều do VAST tự huấn luyện. **[Nguồn](https://github.com/VAST-AI-Research/TripoSR)** | **Bù model yếu.** Đây là lợi thế *về thời gian*: Tripo đang dẫn trước, nhưng Hunyuan3D 2.0 và TRELLIS.2 đã cho tạo 3D có texture miễn phí. Khi model mở đủ tốt, việc "tạo được model 3D đẹp" không còn là lý do để trả tiền cho Tripo. | — (không phải lớp bền). Thực tế Tencent và Microsoft *đã* bước vào mảng này, không cần đợi 6 tháng. |
| **Giao diện và prompt** | Có | Web và Studio nhận chữ, ảnh, bản phác thảo, có Magic Brush để sửa. **[Nguồn](https://cgworld.jp/flashnews/01-202509-Tripo3beta.html)** | **Bù model yếu.** Ô nhập chữ hoặc ảnh là lớp mỏng nhất, ai cũng dựng được trên Hunyuan3D trong vài tuần. | — |
| **Quy trình** | Có | Tripo Studio gồm tạo, chia bộ phận, sửa texture, tự gắn xương; H3.5 thêm kiểm tra khả năng in và tự sửa lỗi. **[Nguồn](https://cgworld.jp/flashnews/01-202506-Tripo-Studio.html)**, **[Nguồn](https://3dprinting.com/news/tripo-ai-previews-h3-5-print-ready-model-and-polipop-print-agent-at-formnext/)** | **Bền, nhưng chỉ một phần.** Model tốt hơn không tự gắn xương, không tự kiểm tra file có in được không, cũng không gom các bước vào một chỗ. Nhưng có một phần đang bị *chính model* làm thay: P2.0 tạo lưới quad ngay từ model, nên bước "sửa lưới" trong quy trình co lại. | Cần: thời gian, phản hồi từ họa sĩ 3D thật về việc từng bước có dùng được không. Tencent mới có model và add-on, chưa có bàn làm việc đầy đủ như Studio *(giả định, cần kiểm tra thêm)*. Quy trình ghép với lớp **tích hợp**: model sửa trong Studio rồi gửi thẳng sang engine. |
| **Tích hợp vào việc hằng ngày** | Có | DCC Bridge cho Unity, Blender, Godot, Maya, ZBrush, Cocos; có API riêng cho developer. **[Nguồn](https://www.tripo3d.ai/blog/tripo-dcc-bridge-guide-hub)** | **Bền.** Model mạnh đến đâu cũng không tự nằm trong Unity hay Blender của dev; phải có người viết và bảo trì plugin cho từng phần mềm. Đây là lớp giữ dev ở lại mạnh nhất. | **Chép được khá nhanh từng plugin**: Tencent ra add-on Blender cho Hunyuan3D chỉ 6 ngày sau khi mở model (27/01/2025) **[Nguồn](https://github.com/Tencent/Hunyuan3D-2)**. Cái khó chép là *độ rộng* (6+ phần mềm) và việc nó ghép với Studio. |
| **Dữ liệu riêng của khách** | Gần như không | Người dùng chỉ đưa vào ảnh hoặc câu mô tả, rồi xuất model ra file mang đi được. Không có kho dữ liệu riêng của khách bị khóa trong Tripo. | Không áp dụng. *Giả định:* Tripo có thể dùng dữ liệu "model nào được giữ, model nào bị tạo lại" để huấn luyện, nhưng em không tìm thấy nguồn công khai nói điều này. | — |
| **Cách đánh giá chất lượng** | Một phần | H3.5 được quảng bá bằng test mù do họa sĩ 3D chấm (Tripo tự công bố); có tiêu chí "in được", "dùng được trong game" thay vì chỉ "đẹp". **[Nguồn](https://www.unite.ai/tripo-ai-previews-print-ready-h3-5-model-and-polipop-printing-agent/)** | **Bền ở mức vừa.** Định nghĩa "tốt" = *dùng được trong engine, in được* là thứ model nền chung không tự biết. Nhưng bằng chứng là số liệu tự công bố, chưa có bên độc lập. | Cần: một nhóm họa sĩ 3D chấm điểm và dữ liệu phản hồi từ người dùng. Có thể chép trong vài tháng nếu đối thủ có ngân sách. |
| **Kênh và lòng tin** | Có một phần | Tripo nói có hơn 3 triệu creator, 35.000 developer, hơn 700 khách doanh nghiệp (số tự công bố) **[Nguồn](https://www.financialcontent.com/article/marketersmedia-2026-1-8-tripo-advances-spatial-intelligence-to-deliver-production-ready-3d-assets-at-scale)**. Nhưng lòng tin bị kéo xuống vì review 1–2 sao về thanh toán và quyền xuất file **[Nguồn](https://www.trustpilot.com/review/tripo3d.ai?page=7)**. | **Bền nhưng đang yếu.** Cộng đồng và hợp đồng doanh nghiệp không phụ thuộc vào model. Nhưng lòng tin về tiền và bản quyền đang là điểm trừ. | Cộng đồng lớn khó chép trong 6 tháng. Nhưng Tencent có sẵn kênh riêng (hệ sinh thái game của Tencent), nên lớp này không chặn được Tencent. |
| **Phụ thuộc model** | Thấp với hãng khác | Tripo dùng model của chính mình, không phụ thuộc OpenAI hay Google. | Đây là con dao hai lưỡi: Tripo không sợ bị hãng khác cắt API, nhưng phải *tự trả chi phí* để giữ model đứng đầu. Nếu model mở bắt kịp, Tripo vẫn có thể đổi sang chạy model mở trong Studio để giảm chi phí *(giả định)*. | — |

**Nối với §2:**
- **Lực kéo** (tạo model trong vài giây) đến chủ yếu từ lớp **model nền**, mà đây lại là lớp bù model yếu. Vì vậy lý do người dùng *đến* với Tripo là lý do dễ mất nhất.
- **Nỗi lo** (lưới xấu, khó dùng cho animation) được giải bằng lớp **quy trình**: gắn xương, P2.0 tạo lưới quad, H3.5 tự sửa lỗi. Lớp này giúp dev chuyển từ prototype sang làm game thật, tức làm JTBD tốt hơn.
- **Lực giữ** mạnh nhất là lớp **tích hợp**: khi đã quen bấm một nút để gửi model từ Studio sang Unity hoặc Blender, việc chuyển sang chạy Hunyuan3D tự cài trên máy sẽ phiền hơn nhiều.

**Bậc 4 · Kết luận:** "Lớp bọc của **Tripo AI** **vừa**, vì lợi thế lớn nhất hiện nay vẫn là model tự làm, đúng phần mà Tencent và Microsoft đang mở mã nguồn miễn phí, còn các lớp bền (quy trình trong Studio, DCC Bridge, tiêu chí 'dùng được trong game và in được') mới bắt đầu ghép với nhau và từng lớp vẫn chép được trong vài tháng. Kết luận này sai nếu dev game vẫn ở lại và trả tiền cho Tripo Studio ngay cả khi một model mã nguồn mở cho chất lượng ngang bằng, ví dụ số người dùng trả phí của Tripo vẫn tăng sau khi Hunyuan3D hoặc TRELLIS ra bản mới mạnh ngang Tripo."


**§4. Dự đoán (6–12 tháng tới)**

**Dự đoán 1** *(loại: mở rộng tính năng)*

- **Dự đoán:** Trong 6–12 tháng tới, Tripo sẽ ra plugin chạy **ngay bên trong game engine** (không cần mở Studio trên trình duyệt), và mở rộng DCC Bridge sang **Unreal Engine**, phần mềm hiện chưa có trong danh sách Bridge.
- **Dựa trên lớp nào ở §3:** đầu tư thêm vào lớp **tích hợp**, vì đây là lớp giữ người dùng mạnh nhất, trong khi lớp model nền đang bị model mã nguồn mở đuổi kịp.
- **Lập luận:** GamesBeat đưa tin số vốn Tripo gọi được sẽ dùng cho hạ tầng API và **plugin gốc cho khách doanh nghiệp** **[Nguồn](https://gamesbeat.com/tripo-ai-raises-150m-for-genai-tools-for-gaming-a-month-after-its-previous-200m-raise/)**. Từng plugin đơn lẻ dễ bị chép (Tencent ra add-on Blender chỉ 6 ngày sau khi mở model), nên Tripo phải đi sâu hơn: nằm hẳn trong engine. Điều này cũng khớp với nhóm khách chuyên nghiệp mà Tripo nhắm tới ở mốc P2.0 (§1), vì nhiều studio lớn dùng Unreal.

**Dự đoán 2** *(loại: đổi cách thu tiền)*

- **Dự đoán:** Mô hình "**tạo model miễn phí, trả tiền khi xuất file hoặc khi dùng công cụ quy trình**" (đang thử với H3.5 Preview) sẽ trở thành cách thu tiền chính, thay cho việc tính credit theo mỗi lần tạo model.
- **Dựa trên lớp nào ở §3:** chuyển nơi thu tiền từ lớp **model nền** (đang mất giá vì model mở miễn phí) sang lớp **quy trình** (gắn xương, sửa lưới, kiểm tra in, xuất file sạch).
- **Lập luận:** Mốc H3.5 ở §1 đã cho tạo miễn phí và chỉ thu tiền khi xuất file. Đồng thời **nỗi lo** ở §2 cho thấy người dùng khó chịu với việc trả credit mà vẫn không xuất được file. Nếu không đổi cách thu tiền cho rõ ràng hơn, Tripo sẽ tiếp tục bị trừ điểm về lòng tin.


**§5. AI Log**

| Việc | AI làm hay bạn làm? | Bạn kiểm chứng/phán đoán lại thế nào? |
|---|---|---|
| Chọn sản phẩm Tripo AI | Cá nhân | Em chọn theo nhu cầu học làm game, rồi hỏi AI xem Tripo có vi phạm điều kiện "không chọn hãng làm model nền" không. |
| Cung cấp cấu trúc memo | Cá nhân | Em gửi file đề bài và memo mẫu để AI tạo khung đúng 5 phần của đề. |
| Tìm nguồn | AI | AI tìm bài đăng của Tripo, báo công nghệ (CG World, Business Wire, GamesBeat) và review trên G2, Trustpilot. |
| Chọn các cột mốc | Cá nhân | Em yêu cầu thêm mốc Tripo H3.5, đọc lại nguồn và giữ các mốc là quyết định lớn, bỏ cập nhật nhỏ. |
| Kiểm tra thời điểm và phạm vi ra mắt | AI | Phân biệt bản preview với bản chính thức, ghi chú chỗ các nguồn lệch ngày (Tripo Studio) và lệch số tiền (gọi vốn). |
| Viết phần "Vì sao chọn" | Cá nhân | Em đưa ý (học làm game, làm asset tốn thời gian, kết nối Blender và Unity), AI viết thành văn. |
| Viết JTBD, bốn lực, §3 và §4 | AI | Em đọc lại, đối chiếu với trải nghiệm của mình, giữ chữ "giả định" ở những chỗ chưa có nguồn. |

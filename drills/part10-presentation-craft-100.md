# Part 10 — 呈現手藝 Presentation Craft（100 drills）

> 誠實說明（description-based）：本檔 100 條 drill 為原創練習設計，參考連結是經搜尋取得的公開頁面入口，依據搜尋結果的標題與摘要描述歸類整理，未逐篇精讀全文、未逐一實測連結內容，亦未驗證各站說法；平台規格（尺寸、規則、披露要求）會變動，實際使用前須以官方最新文件為準。連結只作延伸閱讀入口，不代表背書。

用法：每條含目標／步驟／過關（可量測）／垃圾故障／重做規則。過關未達標即按重做規則重做，不以「差不多」放行。

## 一、三通道呈現 final／clay／wireframe（001–010）

### 001 同機位三聯圖
- 目標：證明形體、材質、拓撲各自成立。
- 步驟：鎖定同一相機/焦距/燈光，依序出 final、clay、wireframe-on-clay，拼三聯圖。
- 過關：三圖主體包圍盒偏差≤2px；遮罩重疊率≥98%。
- 垃圾故障：三圖角度偷偷不同，靠角度掩蓋問題。
- 重做規則：任一圖重渲全組，禁止只換一張。

### 002 Clay 單色灰階
- 目標：剝走材質只看形體。
- 步驟：全場景 override 中灰粗糙材質，保留原燈光渲一張。
- 過關：灰階下仍能說出主體類別與朝向；無純黑死區>15%畫面。
- 垃圾故障：clay 太暗/太亮，形體糊成一團。
- 重做規則：只調曝光與灰值重渲，不改模型充數。

### 003 Wireframe 線寬校準
- 目標：線條可讀又不淹沒形體。
- 步驟：wireframe 疊 clay，試 1/2/3px 三檔，選最小可讀檔。
- 過關：縮至 50% 仍分辨主要 loop；線條覆蓋率<35%。
- 垃圾故障：線太密變黑餅、太疏看不到拓撲。
- 重做規則：改線寬或抽稀顯示層級後重出。

### 004 三角數標註
- 目標：讓預算可核查。
- 步驟：在 wireframe 圖下標 tris、材質數、貼圖尺寸。
- 過關：數字與引擎統計誤差=0；標註字高≥14px。
- 垃圾故障：只寫「低面」無數字，或數字過期。
- 重做規則：重新統計並同步三處標註。

### 005 四向三通道
- 目標：正/側/背/頂都經得起看。
- 步驟：四個正交機位各出三通道，共12格拼圖。
- 過關：12格齊全；背/頂無破洞、浮件、未完成面。
- 垃圾故障：只展示好看的一面，背面爛尾。
- 重做規則：補完背面再重出整套12格。

### 006 特寫通道
- 目標：關節/接縫近看成立。
- 步驟：選最複雜1處，85mm以上焦距出三通道特寫。
- 過關：特寫佔畫面≥60%；接縫無拉伸、穿插。
- 垃圾故障：特寫避開問題區，只拍光滑處。
- 重做規則：改拍問題區，修好才算過。

### 007 材質球對照
- 目標：證明 PBR 參數合理。
- 步驟：final 旁放 albedo/normal/roughness 三張平面圖。
- 過關：三圖尺寸標明；normal 無反向色塊。
- 垃圾故障：貼圖烘了光影，換燈即穿幫。
- 重做規則：重烘無光影貼圖後重出。

### 008 引擎實拍對照
- 目標：離線渲與引擎一致。
- 步驟：同機位截引擎畫面，與 final 並排。
- 過關：色差可解釋；無材質遺失/法線翻轉。
- 垃圾故障：只給離線美圖，引擎裡是另一回事。
- 重做規則：以引擎畫面為準修正材質。

### 009 轉台三段擦拭
- 目標：動態看形體連續性。
- 步驟：8–12秒轉台，中段 wipe 切 clay 再切 wireframe。
- 過關：幀率≥30；切換點主體位置跳動≤3px。
- 垃圾故障：轉台加速掩蓋背面缺陷。
- 重做規則：等速重渲，缺陷修好再交。

### 010 三通道自問自答
- 目標：每通道回答一個問題。
- 步驟：圖下各寫一句：final答質感、clay答形體、wire答拓撲。
- 過關：3句各≤20字且互不重複。
- 垃圾故障：三句都是「好看」式空話。
- 重做規則：重寫到能指出具體證據為止。

參考入口（10）：
1. http://superhivemarket.com/products/frame-perfect?search_id=50751883
2. https://blog.blendedboris.com/artist-case-studies/
3. https://tumexstudio.gumroad.com/l/wyjamm/landing/embed
4. https://projectleuc.com/blog/how-to-present-3d-models
5. https://claudecode.directory/skills/jasmylab-janction/janction-render/blender-clay-wireframe
6. https://setupp.me/guides/3d-artist-portfolio-for-games
7. https://fabrik.io/blog/what-to-include-in-a-3d-modeling-portfolio/
8. http://cgfoundryart.com/guides/3d-artist-portfolio
9. https://www.tripo3d.ai/blog/explore/3d-portfolio
10. https://www.facebook.com/reel/3529504573883635/

## 二、180px 剪影測試（011–020）

### 011 180px 黑剪影
- 目標：小尺寸仍認得出。
- 步驟：主體填純黑、縮至180px寬、白底檢視。
- 過關：3秒內說出類別與朝向；不靠內部細節。
- 垃圾故障：縮小變一團黑餅。
- 重做規則：放大標誌性外形後重測。

### 012 180px 反白版
- 目標：深底同樣成立。
- 步驟：白剪影放深色底，180px檢視。
- 過關：與黑版辨識結論一致。
- 垃圾故障：只在白底成立，深底邊緣消失。
- 重做規則：調整外形對比/描邊策略重測。

### 013 負空間盤點
- 目標：肢體與軀幹有空隙。
- 步驟：標出剪影內所有負空間洞與缺口。
- 過關：至少2處清晰負空間；手臂不黏軀幹。
- 垃圾故障：四肢黏成一塊矩形。
- 重做規則：改姿勢拉開肢體再測。

### 014 標誌外形唯一性
- 目標：有一個記得住的邊緣事件。
- 步驟：圈出最獨特外形特徵，遮住其餘再看。
- 過關：只看該特徵能聯想到主體。
- 垃圾故障：特徵全是小裝飾，縮小即消失。
- 重做規則：把特徵放大至佔高≥10%。

### 015 同族群排排站
- 目標：與同類角色可區分。
- 步驟：同族5個剪影同高並排，隨機抽認。
- 過關：抽認正確率≥4/5。
- 垃圾故障：全族同一輪廓換色而已。
- 重做規則：逐個改比例/標誌外形。

### 016 180px 灰階色塊
- 目標：色塊分區小尺寸可讀。
- 步驟：去飽和只留明度，縮180px。
- 過關：主色塊分區≥3且邊界清楚。
- 垃圾故障：明度全擠中灰，糊成一片。
- 重做規則：拉開明度階梯重測。

### 017 眯眼/模糊測試
- 目標：遠看焦點正確。
- 步驟：高斯模糊或眯眼看全圖。
- 過關：第一眼落點=預定焦點。
- 垃圾故障：焦點散落、背景搶戲。
- 重做規則：壓暗背景/提亮焦點重測。

### 018 翻轉鏡像測試
- 目標：打破熟悉感盲點。
- 步驟：水平翻轉剪影再判讀。
- 過關：翻轉後無明顯歪斜/不對稱事故。
- 垃圾故障：翻轉才發現頭歪、肢體錯位。
- 重做規則：修正形體後雙向重測。

### 019 道具分離測試
- 目標：關鍵道具不黏身體。
- 步驟：道具與身體間留空隙，180px檢視。
- 過關：道具輪廓完整可辨，間隙≥4px。
- 垃圾故障：道具貼身變成身體凸起。
- 重做規則：移開道具或改握持姿勢。

### 020 尺寸階梯記錄
- 目標：知道在哪個尺寸失效。
- 步驟：輸出360/180/90/45px四檔並記錄失效點。
- 過關：180px過關；失效尺寸有記錄。
- 垃圾故障：只看大圖自嗨。
- 重做規則：未過180px不得進精修階段。

參考入口（10）：
1. https://ducklygen.com/blog/mascot-that-reads-at-favicon-size
2. https://genflick.com/blog/design-a-cartoon-character-silhouette-for-small-panels
3. https://learnr.io/learn/character-design
4. https://github.com/chasexu168340-rgb/codex-skills/blob/HEAD/character-design/references/patterns.md
5. https://emily.art/blog/why-every-character-i-design-starts-as-a-silhouette/
6. https://www.tutuajans.com/en/blog/the-silhouette-test-is-your-character-recognisable-in-the-dark.sh
7. https://seemerce.com/en/learn/graphic-design/illustration/character-design/silhouette/
8. https://www.skillopedia.ai/skills/gamedev-2d-art-character-design
9. https://androidexperto.com/what-makes-a-fictional-character-design-visually-appealing/
10. https://roastyourlogo.com/guides/test-your-logo-before-printing

## 三、固定機位 before／after（021–030）

### 021 機位鎖定檔
- 目標：改版前後可公平比較。
- 步驟：改版前存相機參數檔（位置/焦距/曝光），改版後載入同一檔。
- 過關：兩圖地平線偏差≤2px。
- 垃圾故障：改版圖偷偷推近顯得更精細。
- 重做規則：用原機位重拍 after。

### 022 同光同曝光
- 目標：差異來自作品非打光。
- 步驟：兩圖同燈光組、同曝光、同色彩管理。
- 過關：背景灰值差≤3%。
- 垃圾故障：after 加戲劇光冒充進步。
- 重做規則：還原燈光重渲。

### 023 滑桿疊圖檢驗
- 目標：像素級對齊。
- 步驟：兩圖疊合做 slider/洋蔥皮檢查。
- 過關：靜態背景重合率≥99%。
- 垃圾故障：對不齊還硬拼，邊緣重影。
- 重做規則：重新對齊或重拍，不許拉伸遷就。

### 024 差異清單對圖
- 目標：改了什麼逐項可指。
- 步驟：列差異清單，每項在圖上標號。
- 過關：清單項數=標號數，無未標改動。
- 垃圾故障：只說「全面優化」。
- 重做規則：補清單或撤回宣稱。

### 025 未改區聲明
- 目標：誠實交代沒改什麼。
- 步驟：標出未改區域/已知問題。
- 過關：至少列2項未改/未修。
- 垃圾故障：只報喜不報憂。
- 重做規則：補上未改清單再交付。

### 026 同尺寸同裁切
- 目標：版式不造假。
- 步驟：兩圖同像素尺寸、同裁切、同留白。
- 過關：尺寸完全一致；主體佔比差≤1%。
- 垃圾故障：after 裁掉爛邊緣。
- 重做規則：用原裁切重出。

### 027 標籤同位
- 目標：標籤不遮擋證據。
- 步驟：before/after 標籤同位置同字級，避開主體。
- 過關：標籤不遮主體任何部分。
- 垃圾故障：標籤蓋住缺陷處。
- 重做規則：移標籤重出。

### 028 三段進程圖
- 目標：中間態也可查。
- 步驟：before→中途→after 三圖同機位。
- 過關：三圖對齊；進程邏輯連貫。
- 垃圾故障：只給首尾，中間偷換方案。
- 重做規則：補中途圖或說明換方案。

### 029 反向檢驗
- 目標：after 真的比較好。
- 步驟：遮住標籤盲選哪張較好。
- 過關：盲選選中 after（或能說出取捨）。
- 垃圾故障：盲選選 before 還宣稱進步。
- 重做規則：承認退步並回滾或再改。

### 030 版本號入圖
- 目標：可追溯。
- 步驟：圖角標版本號與日期。
- 過關：兩圖版本/日期齊全可查。
- 垃圾故障：圖流傳後不知哪版。
- 重做規則：補標後重發，舊圖作廢聲明。

參考入口（10）：
1. https://frameword.studio/blog/before-after-template/
2. https://combinemyimages.com/blog/before-and-after-photo-comparison-guide
3. https://rendimension.com/blog/3d-rendering-for-a-before-and-after-comparison-for-a-client/
4. https://prompt-render.com/en/blog/how-to-create-a-before-and-after-renovation-render-comparison
5. https://aiproinstitute.com/before-after-transformation-visual/
6. https://www.allthedamn.tools/image-comparison/
7. https://onlinetoolsforge.com/en/blog/image-comparison-slider-guide/
8. https://imgtweak.com/compare-images
9. https://dozenkit.com/tools/image-comparison-slider
10. https://scanly.co/image-comparison

## 四、Contact sheet 聯絡表（031–040）

### 031 全量聯絡表
- 目標：先看全貌再選。
- 步驟：候選全數上表，編號+檔名，每頁≤20格。
- 過關：格數=候選數；編號唯一可引用。
- 垃圾故障：只挑好看的先刪證據。
- 重做規則：全量重上表再選。

### 032 三遍淘汰法
- 目標：分遍降決策負荷。
- 步驟：第一遍刪技術廢片、第二遍同組比優、第三遍組全集。
- 過關：每遍有記錄；最終入選數達目標±10%。
- 垃圾故障：一遍定生死、邊選邊修圖。
- 重做規則：重跑三遍並留記錄。

### 033 同組並排比優
- 目標：相似幀選一。
- 步驟：同場景幀並排同尺寸，圈選勝者。
- 過關：每組只留1張（或註明理由留2）。
- 垃圾故障：留一堆近重複充數。
- 重做規則：強制每組淘汰至1張。

### 034 編號回覆制
- 目標：選擇可無歧義傳達。
- 步驟：選圖只報編號，核對編號對應檔案。
- 過關：報號與檔案對應100%正確。
- 垃圾故障：「左邊第三張」式溝通。
- 重做規則：改編號制重選。

### 035 覆蓋缺口檢查
- 目標：全集無盲區。
- 步驟：對照需求清單（場景/功能/情緒）打勾。
- 過關：每項需求至少1張入選。
- 垃圾故障：全是同一場景美圖。
- 重做規則：補拍缺口再組表。

### 036 縮圖可讀格距
- 目標：格子大小合決策。
- 步驟：決策用表每頁≤20格，格寬足辨表情/動作。
- 過關：手機上看仍能分辨每格內容。
- 垃圾故障：塞48格變郵票牆。
- 重做規則：拆頁放大重出。

### 037 淘汰理由欄
- 目標：刪得有據。
- 步驟：每張淘汰寫一詞理由（糊/重/暗/偏）。
- 過關：淘汰圖理由覆蓋率100%。
- 垃圾故障：憑感覺刪、無法復盤。
- 重做規則：補理由或恢復重選。

### 038 入選排序表
- 目標：順序即敘事。
- 步驟：入選圖按展示順序編新號上表。
- 過關：前4張能獨立講清主題。
- 垃圾故障：順序隨機、重點埋後面。
- 重做規則：重排並說明排序邏輯。

### 039 隔夜重看
- 目標：新鮮眼覆核。
- 步驟：隔至少4小時重看聯絡表再定稿。
- 過關：覆核後改動有記錄。
- 垃圾故障：當場定稿、疲勞選圖。
- 重做規則：延後定稿重看一遍。

### 040 聯絡表存檔
- 目標：決策可追溯。
- 步驟：聯絡表連同入選/淘汰記錄存檔。
- 過關：日後能還原當時全候選與選擇。
- 垃圾故障：只留成品、過程消失。
- 重做規則：補存檔，缺失部分註明。

參考入口（10）：
1. https://photoclear.co.uk/proof-not-polish-client-contact-sheet-workflow/
2. https://www.contactsheetkit.com/blog/how-to-create-contact-sheets-online-for-free
3. https://contactsheetstudio.com/guides/how-to-get-clients-to-pick-photos
4. https://frameandfocal.com/post-processing/contact-sheets-workflow-give-go
5. https://www.hansvaneijsden.com/about/workflow/
6. https://cameratimes.org/how-to-make-a-contact-sheet-in-lightroom-classic/
7. https://queststudio.io/blog/contact-sheet-lightroom-classic
8. https://shotkit.com/contact-sheet-lightroom/
9. https://pcglance.com/make-contact-sheet-lightroom/
10. https://contact-sheet-maker.vibiz.app/blog/how-to-cull-photos

## 五、Key art／capsule 主視覺（041–050）

### 041 一圖一承諾
- 目標：半秒講清賣點。
- 步驟：寫一句承諾（主角在做什麼/感覺），構圖只服務它。
- 過關：陌生人5秒能複述承諾要點。
- 垃圾故障：塞滿角色道具世界觀，焦點全無。
- 重做規則：刪至單一焦點重構。

### 042 最小尺寸先行
- 目標：小圖成立才放大。
- 步驟：先做120px寬版，再放大做大圖。
- 過關：120px下主體與標題可辨。
- 垃圾故障：大圖精美、小圖糊餅。
- 重做規則：以小圖為準簡化重做。

### 043 標題留白預留
- 目標：logo 是構圖一部分。
- 步驟：草圖階段預留標題區，保持該區安靜。
- 過關：標題區無臉/無高頻細節。
- 垃圾故障：成品硬貼標題遮主體。
- 重做規則：重構圖留白再上標題。

### 044 灰階價值三塊
- 目標：明度先成立。
- 步驟：轉灰階分亮/中/暗三塊檢查。
- 過關：主體與背景明度差≥30%。
- 垃圾故障：靠色相分離、灰階黏在一起。
- 重做規則：重排明度再上色。

### 045 類型訊號檢查
- 目標：一眼知類型。
- 步驟：遮標題只看圖，判讀類型/情緒。
- 過關：判讀與目標類型一致。
- 垃圾故障：溫馨遊戲做成恐怖海報。
- 重做規則：調整色彩/姿勢訊號重測。

### 046 動詞而非站姿
- 目標：畫面有事發生。
- 步驟：主角處於動作中途而非站著看遠方。
- 過關：畫面含明確動詞瞬間。
- 垃圾故障：電影海報式站姿無玩法暗示。
- 重做規則：改動作瞬間重構。

### 047 多裁切安全區
- 目標：寬/直/方都活。
- 步驟：主體與標題放中央安全區，逐一裁切驗證。
- 過關：920×430、748×896、600×900三裁切皆成立。
- 垃圾故障：直式裁掉主角頭。
- 重做規則：擴畫布/移主體重裁。

### 048 競品牆測試
- 目標：貨架上找得到。
- 步驟：把圖縮小混入同類競品截圖牆。
- 過關：1秒內能定位自己。
- 垃圾故障：與鄰居同色同構圖淹沒。
- 重做規則：改主色/構圖差異化。

### 049 雙案盲測
- 目標：用數據選案。
- 步驟：兩案同完成度、隨機標籤、問陌生玩家點哪張。
- 過關：有效票≥30；勝幅記錄在案。
- 垃圾故障：朋友投票/完成度不等。
- 重做規則：重測至樣本足夠。

### 050 合規自查
- 目標：不觸平台規則。
- 步驟：查圖上文字僅遊戲名/副標，無獎項分數折扣字樣。
- 過關：違規文字=0；尺寸符合官方規格。
- 垃圾故障：加「好評如潮」字樣。
- 重做規則：刪違規元素重出。

參考入口（10）：
1. https://indie-games-kakurega.pages.dev/en/articles/steam-capsule-art-guide
2. https://games.gg/news/steam-capsule-art-guide/
3. https://playtested.guide/make-games/guides/steam-store-page-and-capsules/
4. https://blog.makko.ai/steam-capsule-design/
5. https://www.trapplan.com/en/blog/key-art-that-sells-a-game
6. https://www.krasskollektiv.com/blog/what-makes-great-game-key-art
7. （參考入口與前檔重複，已去重，不重列連結）
8. https://judge.pics/guides/steam-capsule-test
9. https://getindiely.com/blog/steam-capsule-ab-testing-guide
10. https://altheragames.com/en/blog/steam-page-optimization

## 六、Trailer beats 預告節拍（051–060）

### 051 0–5秒鉤子
- 目標：開場即玩法。
- 步驟：第一鏡放最獨特玩法瞬間，無 logo 無慢搖。
- 過關：5秒內出現核心動詞。
- 垃圾故障：logo+風景空鏡耗掉10秒。
- 重做規則：剪掉開場廢鏡重剪。

### 052 節拍表先行
- 目標：先寫表再拍。
- 步驟：寫 beat sheet：時間/畫面/任務，總長60–90秒。
- 過關：每 beat 有任務；總時長吻合±5秒。
- 垃圾故障：拍一堆素材再拼湊。
- 重做規則：補節拍表後按表重剪。

### 053 核心循環三現
- 目標：動詞重複有變化。
- 步驟：核心動作在3種情境各出現一次。
- 過關：3次情境可區分、不重複鏡頭。
- 垃圾故障：同一鏡頭用三次。
- 重做規則：補拍變化情境。

### 054 靜音可讀
- 目標：無聲也懂。
- 步驟：靜音全程看一遍，記錄不懂處。
- 過關：靜音下能說出類型與玩法。
- 垃圾故障：靠旁白解釋才懂。
- 重做規則：改鏡頭/加短字卡（每卡≤6詞）。

### 055 升級曲線
- 目標：後段更大更快。
- 步驟：鏡頭長度漸短、 stakes 漸高，峰值留長。
- 過關：後半平均鏡長<前半；峰值鏡≥3秒。
- 垃圾故障：全程同一節奏平推。
- 重做規則：重排鏡序做升級。

### 056 音樂節拍剪接
- 目標：切點落在拍上。
- 步驟：先定音樂，標強拍，切點對齊。
- 過關：主要切點與強拍偏差≤2幀。
- 垃圾故障：畫面音樂各走各的。
- 重做規則：對拍重剪。

### 057 字卡節制
- 目標：文字只補畫面缺口。
- 步驟：字卡2–4張，每張停留可讀兩遍。
- 過關：字卡總時長≤15%片長。
- 垃圾故障：滿屏文字說明書。
- 重做規則：刪字卡改用畫面說。

### 058 結尾單一行動
- 目標：看完知下一步。
- 步驟：結尾卡：名稱+一個行動（如加入願望清單）。
- 過關：行動只有1個；停留≥3秒。
- 垃圾故障：結尾塞五個連結資訊。
- 重做規則：刪至單一行動。

### 059 微預告自查
- 目標：自動截取不翻車。
- 步驟：檢查全片任意6個1秒片段拼起來是否好看。
- 過關：無黑屏/菜單/靜止長鏡頭被截中。
- 垃圾故障：中段黑屏被自動截成門面。
- 重做規則：填補死區鏡頭。

### 060 15秒短版
- 目標：社群版獨立成立。
- 步驟：剪15秒版：鉤子+動詞+名稱卡。
- 過關：15秒內三要素齊全。
- 垃圾故障：把長版隨便截頭15秒。
- 重做規則：按短版結構重剪。

參考入口（10）：
1. https://gamedesignerx.com/blog/cut-the-trailer-before-you-film-it-a-shot-list-for-your-game-s-first-75-seconds
2. https://ayzastudio.com/blog/game-trailer-tips/
3. https://thefoundersc.com/news/how-to-make-a-game-trailer-a-step-by-step-guide-for-devs-35aa
4. https://reelstyles.com/blog/how-to-make-an-indie-game-trailer
5. https://twotidesgame.com/articles/how-to-make-a-game-trailer/
6. https://getindiely.com/blog/steam-trailer-guide
7. https://www.asendify.co/blog/what-should-the-first-seconds-of-a-steam-game-trailer-show/
8. https://steamreviewspy.com/guides/steam-trailer-first-seconds-microtrailer
9. https://wishlistlab.io/guides/steam-trailer-tips
10. https://abratabia.com/game-marketing/game-trailers.php

## 七、Screenshot selection 截圖挑選（061–070）

### 061 第一張核心循環
- 目標：首圖答「玩什麼」。
- 步驟：首圖放核心玩法進行中，含玩家視角。
- 過關：遮名後陌生人能說類型與動作。
- 垃圾故障：首圖是標題畫面/空風景。
- 重做規則：換核心玩法圖置首。

### 062 一圖一問題
- 目標：每張答新問題。
- 步驟：為每張寫它回答的問題，刪重複問題圖。
- 過關：問題清單無重複；圖數8–12。
- 垃圾故障：八張同一地城換敵人。
- 重做規則：刪重複、補新問題圖。

### 063 第二張獨特鉤子
- 目標：差異點緊隨其後。
- 步驟：第二張放獨有機制/賣點。
- 過關：與首圖問題不同且為獨有。
- 垃圾故障：鉤子埋到第六張。
- 重做規則：提前至第二張。

### 064 多樣性證明
- 目標：世界不止一間房。
- 步驟：至少3種場景/色調/時段入選。
- 過關：場景種類≥3。
- 垃圾故障：全圖同一色調場景。
- 重做規則：補拍異場景。

### 065 進程與 payoff
- 目標：有目標可追求。
- 步驟：一張後期/升級/首領高光圖。
- 過關：能看出成長或高潮。
- 垃圾故障：只展示新手村。
- 重做規則：補後期圖（須真實存在）。

### 066 UI 在場圖
- 目標：玩家知怎麼操作。
- 步驟：至少1–2張含真實 HUD/UI。
- 過關：UI 可讀且為實際介面。
- 垃圾故障：全圖藏 UI 像概念圖。
- 重做規則：補 UI 圖。

### 067 300px 縮圖檢驗
- 目標：小圖仍可讀。
- 步驟：每張縮至300px寬檢視。
- 過關：動作/主體仍可辨。
- 垃圾故障：縮小變色塊噪音。
- 重做規則：換更乾淨瞬間/拉近鏡頭。

### 068 真實畫面原則
- 目標：截圖即遊戲。
- 步驟：用原生解析度實機截圖，無後加特效。
- 過關：≥1920×1080、16:9；無合成元素。
- 垃圾故障：加遊戲沒有的 bloom/光效。
- 重做規則：重截原畫面。

### 069 全年齡安全圖
- 目標：曝光不被過濾。
- 步驟：備至少4張全年齡適宜圖置前。
- 過關：前4張無血腥/敏感內容。
- 垃圾故障：前排全是血漿圖被限流。
- 重做規則：調整排序/補安全圖。

### 070 檔名與順序表
- 目標：素材可管理。
- 步驟：描述性檔名+順序表（槽位/問題/檔名）。
- 過關：檔名能望文生義；順序表齊全。
- 垃圾故障：screenshot_001 一排。
- 重做規則：改名並建表。

參考入口（10）：
1. https://manalens.dev/blog/how-many-screenshots-steam-page
2. https://manalens.dev/blog/steam-screenshots-short-description-guide
3. https://www.trapster.gg/blog/steam-screenshots
4. https://getindiely.com/blog/steam-screenshots-guide
5. https://wishlist-whetstone.vercel.app/guides/steam-screenshots-order-how-many.html
6. https://presskit.gg/field-guides/how-to-take-game-screenshots
7. https://presskit.gg/field-guides/game-trailers-screenshots-guide
8. https://presskit.gg/blog/how-to-create-press-kit-game
9. https://pknexus.app/how-to-make-a-press-kit
10. https://gamestart.com/guides/game-press-kit

## 八、Self-verification checklist 自我驗證清單（071–080）

### 071 全尺寸逐張看
- 目標：不靠縮圖交貨。
- 步驟：每張成品100%放大逐張檢視並記錄。
- 過關：檢視記錄覆蓋100%成品。
- 垃圾故障：只看縮圖就發。
- 重做規則：逐張重看補記錄。

### 072 四角掃描
- 目標：邊角藏事故。
- 步驟：專查四角：浮水印、游標、除錯字、裁切。
- 過關：四角異常=0。
- 垃圾故障：角落留 FPS 計數器。
- 重做規則：清理後重出全圖。

### 073 數值核對
- 目標：數字與實物一致。
- 步驟：圖上/文案數字逐一對源頭核對。
- 過關：數字誤差=0；來源可指。
- 垃圾故障：憑記憶寫三角數/尺寸。
- 重做規則：查源頭更正並註明。

### 074 翻轉+灰階雙檢
- 目標：換眼光找錯。
- 步驟：成品翻轉看一遍、灰階看一遍。
- 過關：兩檢各記錄至少1項觀察。
- 垃圾故障：只用習慣視角看。
- 重做規則：補雙檢再交付。

### 075 小尺寸終檢
- 目標：交付尺寸實測。
- 步驟：按實際展示尺寸（手機/縮圖）看成品。
- 過關：實際尺寸下文字可讀、焦點成立。
- 垃圾故障：只在大螢幕看。
- 重做規則：按實際尺寸修。

### 076 連結/檔案實開
- 目標：交付物打得開。
- 步驟：親自打開每個交付檔/連結（無痕模式）。
- 過關：開啟成功率100%；版本正確。
- 垃圾故障：發錯舊版/死連結。
- 重做規則：換正確檔並重驗。

### 077 清單勾選留痕
- 目標：驗證有證據。
- 步驟：清單逐項勾選+日期，附成品版本號。
- 過關：勾選率100%或未勾項有說明。
- 垃圾故障：口頭說「看過了」。
- 重做規則：補清單留痕。

### 078 已知問題欄
- 目標：缺陷不藏。
- 步驟：交付附已知問題/未驗證項清單。
- 過關：清單存在；無「完美」宣稱。
- 垃圾故障：藏缺陷等對方發現。
- 重做規則：補問題欄再交。

### 079 對照需求逐項
- 目標：做的是被要求的。
- 步驟：拿原始需求逐項對成品打勾。
- 過關：需求項覆蓋100%或缺項已聲明。
- 垃圾故障：做得很美但答非所問。
- 重做規則：補缺項或聲明取捨。

### 080 冷卻後終看
- 目標：隔夜眼光。
- 步驟：間隔至少1小時後最後看一遍再發。
- 過關：終看時間與首看間隔有記錄。
- 垃圾故障：剛做完立刻發。
- 重做規則：延後發布補終看。

參考入口（10）：
1. https://github.com/benprem/business-brain/blob/HEAD/.claude/skills/site-qa-checklist/SKILL.md
2. https://pixelwise.z.tools/guides/design-qa-checklist/
3. https://claudemarketplaces.com/skills/dylanfeltus/skills/visual-qa
4. https://skillmd.com/skills/toingseeker/design-review
5. https://raw.githubusercontent.com/shinyobjectz/raea/HEAD/skills/blender/pack/blender-asset-qa/SKILL.md
6. https://gen3dly.com/blogs/ai-3d-asset-qa-checklist
7. https://assethub.io/blog/ai-3d-asset-qa-checklist
8. http://mcpbeat.com/skills/calesthio/neural-reality-capture/
9. https://affpapa.org/en/nevibecode/skills/neural-reality-capture
10. https://www.plario.io/blog/the-video-qc-checklist-what-to-check-before-final-delivery

## 九、Taste decisions list 品味決策清單（081–090）

### 081 決策即時記錄
- 目標：邊做邊記非事後編。
- 步驟：製作中隨手記未被指定的品味選擇。
- 過關：交付清單與過程記錄吻合。
- 垃圾故障：事後憑記憶補寫。
- 重做規則：下次即時記；本次註明回憶性質。

### 082 一項一決策
- 目標：逐項可批可否。
- 步驟：每項獨立成條：選了什麼。
- 過關：每條只含1個決策。
- 垃圾故障：一條塞五個選擇無法逐批。
- 重做規則：拆條重列。

### 083 附被否選項
- 目標：看見取捨。
- 步驟：每項附至少1個考慮過的替代方案。
- 過關：替代方案覆蓋率100%。
- 垃圾故障：只報結果不報選項。
- 重做規則：補替代方案。

### 084 附理由一句
- 目標：理由可檢驗。
- 步驟：每項一句理由（效果/成本/風險）。
- 過關：理由非「好看」空話。
- 垃圾故障：理由全是感覺詞。
- 重做規則：改寫為可觀察效果。

### 085 標影響範圍
- 目標：知改動牽連。
- 步驟：標每項影響的畫面/系統範圍。
- 過關：範圍標註齊全。
- 垃圾故障：改一處崩三處不知。
- 重做規則：補範圍評估。

### 086 標可逆性
- 目標：知反悔成本。
- 步驟：標每項可逆/難逆/不可逆。
- 過關：三級標註齊全。
- 垃圾故障：不可逆選擇混在清單裡。
- 重做規則：突出不可逆項先批。

### 087 待批狀態欄
- 目標：決策有狀態。
- 步驟：每項標待批/已批/已否/被取代。
- 過關：狀態與實際批示一致。
- 垃圾故障：批過的又重問。
- 重做規則：更新狀態欄。

### 088 否決不刪檔
- 目標：歷史可查。
- 步驟：被否項保留並註明否決理由。
- 過關：否決項可追溯。
- 垃圾故障：刪掉否決項假裝沒想過。
- 重做規則：恢復記錄。

### 089 清單置於交付末
- 目標：批閱動線順。
- 步驟：清單放交付結尾，編號供逐項回覆。
- 過關：編號連續；可逐項引用。
- 垃圾故障：清單散落各處。
- 重做規則：彙整置末編號。

### 090 批示回寫
- 目標：閉環。
- 步驟：收到批示後回寫清單並註日期。
- 過關：每項批示有日期記錄。
- 垃圾故障：批了但下版又做回舊樣。
- 重做規則：回寫並對照下版。

參考入口（10）：
1. https://brainy.ink/paper/design-decision-log
2. https://www.uiguides.com/guides/how-to-document-design-decisions
3. https://www.fernandoux.com/en/wiki/artifacts/design-decision-log/
4. https://gamedesignerx.com/blog/write-it-down-once-a-design-decision-log-that-stops-your-team-re-arguing-the-same-call
5. https://skillmd.com/skills/gabrielmoreira/architecture-decision-records
6. https://markdific.com/templates/markdown/architecture-decision-record/
7. https://dev.agentlefs.com/context/Lukk17/agent-standards/.agents/skills/architecture-decision-records/SKILL.md
8. https://softwaremadeclear.com/architecture-decision-records/
9. https://skillsmixer.com/skill/cursor/architecture-decision-records
10. https://skills.cat/skills/lv416e/dotfiles/architecture-decision-records

## 十、Delivery honesty labels 交付誠實標籤（091–100）

### 091 概念/實機標籤
- 目標：不冒充。
- 步驟：每圖標：概念圖/目標渲/引擎實拍/實機截圖。
- 過關：標籤覆蓋100%；與來源一致。
- 垃圾故障：概念圖當實機圖發。
- 重做規則：補標籤並更正宣稱。

### 092 樣本/成品標籤
- 目標：階段清楚。
- 步驟：標樣本/半成品/成品，樣本註明未含部分。
- 過關：階段標籤齊全。
- 垃圾故障：樣本當成品交。
- 重做規則：降格標籤重交。

### 093 AI 參與標籤
- 目標：來源透明。
- 步驟：標 AI 生成/輔助部分及人工修改程度。
- 過關：AI 參與範圍可指認。
- 垃圾故障：AI 圖冒充手繪/實拍。
- 重做規則：補披露。

### 094 未驗證標籤
- 目標：沒測就說沒測。
- 步驟：未實測項標「未驗證」並寫驗證方法。
- 過關：未驗證項無一冒充已測。
- 垃圾故障：模擬結果當實機結果。
- 重做規則：改標未驗證。

### 095 估計/實測標籤
- 目標：數字分級。
- 步驟：數字標實測或估計，估計給範圍。
- 過關：數字標級覆蓋100%。
- 垃圾故障：估計寫成精確值。
- 重做規則：改範圍+估計標籤。

### 096 版本與日期標籤
- 目標：時效清楚。
- 步驟：交付標版本號、日期、對應 build。
- 過關：三項齊全可對照。
- 垃圾故障：舊圖冒充新版。
- 重做規則：補標並作廢舊圖。

### 097 素材授權標籤
- 目標：權利清楚。
- 步驟：第三方素材標來源與授權範圍。
- 過關：素材來源可查。
- 垃圾故障：來歷不明素材混入。
- 重做規則：移除或補授權證明。

### 098 後製程度標籤
- 目標：修圖不瞞。
- 步驟：截圖/渲染標後製項目（調色/合成/去 UI）。
- 過關：後製清單與實際一致。
- 垃圾故障：重度合成當原圖。
- 重做規則：補後製清單。

### 099 已知缺陷標籤
- 目標：問題先講。
- 步驟：交付首段列已知缺陷與影響。
- 過關：缺陷在對方發現前已列明。
- 垃圾故障：等被抓包才承認。
- 重做規則：補缺陷欄重發。

### 100 標籤一致性終查
- 目標：全套標籤不矛盾。
- 步驟：核對圖、文、檔名標籤互相一致。
- 過關：矛盾數=0。
- 垃圾故障：圖標實機、文案寫概念。
- 重做規則：統一標籤重發。

參考入口（10）：
1. https://mojolabs.nz/building-a-simple-honest-steam-page-that-doesnt-lie/
2. https://hothardware.com/news/new-steam-policy-requires-developers-to-include-real-screenshots
3. https://www.gamereactor.eu/steam-cracks-down-on-misleading-screenshots/
4. https://indiegames.shop/when-the-trailer-isn-t-the-game-managing-hype-after-concept-
5. https://gaming-shop.co.uk/spotting-ai-art-a-shopper-s-guide-to-identifying-ai-generate
6. https://markan.games/guides/steam-ai-disclosure/
7. https://aigamelab.dev/steam-ai-policy
8. https://publishers.bitbite.games/guides/steam-ai-generated-content-disclosure-rules/
9. https://www.8frame.co/blog/ai-art-for-steam-store-page
10. https://playablefromdayone.com/guides/steam-capsule-art

## 十條原則

1. 同條件比較：機位、光線、尺寸鎖定，差異才可信。
2. 小尺寸先行：180px／120px 過關才准精修大圖。
3. 一圖一任務：每張圖回答一個問題，重複即刪。
4. 全貌先於挑選：聯絡表看全候選，再三遍淘汰。
5. 焦點唯一：一個主體、一個承諾、一個結尾行動。
6. 靜音與灰階雙檢：去掉聲音與顏色仍成立才算成立。
7. 數字必標級：實測／估計／未驗證分開寫，不混充。
8. 品味決策留痕：選了什麼、否了什麼、理由一句，逐項待批。
9. 標籤即誠實：概念／樣本／實機／AI 參與，圖文檔名一致。
10. 自檢留證據：逐張全尺寸看過並勾選記錄，才叫驗證。

## 對應 虛擬角色／遊戲

- 虛擬角色（虛擬助手形象）：三通道呈現其模型/形象圖（001–010）、180px 剪影認人（011–020）、改版固定機位對照（021–030）、形象候選聯絡表挑選（031–040）；交付一律標 AI 參與與樣本/成品階段（091–100）。
- 暗黑奇幻遊戲：槍械/敵人三通道與剪影辨識、capsule 主視覺與截圖首圖核心循環、trailer 首 5 秒鉤子；恐怖氛圍圖須備全年齡安全前排圖（069）。
- 體素遊戲THE LAST PSALM：體素角色/怪物剪影排排站、key art 多裁切、截圖多樣性（場景/進程/UI）與品味決策清單逐項批（081–090）。
- 開放城市遊戲：白鴿剪影 180px 辨識、聯絡表挑宣傳幀、短版 trailer 節拍；概念圖與實機畫面嚴格分標，不以概念冒充實機。
- 通用：任何視覺交付先跑自驗清單（071–080），末附品味決策清單與誠實標籤，未驗證項明寫未驗證。

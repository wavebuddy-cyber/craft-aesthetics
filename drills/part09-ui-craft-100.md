# Part 09 — UI craft 介面手藝（100 練習）

> 誠實說明：本檔為 description-based 練習設計——參考連結來自公開搜尋結果的標題與摘要描述，未逐頁精讀全文、未實測任何遊戲或工具；連結只作入口，內容以開啟原文為準。練習的過關數字為自訂可量測門檻，非業界標準宣稱。

用法：每題做一屏/一組元件，截圖存檔，按「過關」量測；不過按「重做規則」重做，不加裝飾掩蓋。


## 一、層級 Hierarchy

參考入口（10）：
- https://gamblehub.io/wiki/ux/visual-hierarchy/
- https://www.mygamedesign.com/how-do-you-communicate-complex-systems-through-visual-design/
- https://www.tutuajans.com/en/blog/contrast-and-readability-where-should-the-player-look.sh
- https://generalistprogrammer.com/tutorials/game-ui-design-best-practices
- https://ux.detroit3d.com/foundations/gestalt-visual-perception.html
- https://github.com/jeffreytse/grimoire-core/blob/HEAD/skills/design/ui-ux/skills/apply-gestalt-principles/SKILL.md
- https://github.com/dereyurtali/ux-principles-skill/blob/HEAD/skills/ux-principles-skill/references/design-principles.md
- https://sarvkit.com/DesignKit/guides/ui-design-principles-guide/
- https://www.skill.fish/skill/design-principles-mastery-1
- https://mechanicsofmagic.com/2022/04/23/visual-design-of-games-persona-5/

### 001 一屏一主角
- 目標：只留一個P1
- 步驟：列全元素→排P1-P4→其餘降對比/縮小
- 過關：瞇眼3秒指出P1，5人中≥4人一致
- 垃圾故障：兩個同大同亮按鈕搶眼
- 重做規則：刪至剩1個P1再重排

### 002 五秒掃讀
- 目標：陌生人秒懂畫面用途
- 步驟：截圖→遮標題→計時問三問題
- 過關：5秒內答對用途/主行動/狀態≥2項
- 垃圾故障：要讀說明文字才懂
- 重做規則：放大主行動、刪裝飾重測

### 003 灰階層級
- 目標：去色仍分主次
- 步驟：轉灰階→標明暗序→調value差
- 過關：灰階下P1最亮或最暗且獨一
- 垃圾故障：靠顏色分層，灰階全糊
- 重做規則：只改明暗不改色相重做

### 004 間距分組
- 目標：不用框也分組
- 步驟：組內8px、組間≥24px→刪分隔線
- 過關：刪框後分組判讀正確率≥90%
- 垃圾故障：框中框、每組套卡
- 重做規則：先刪全部框，只用間距

### 005 對齊軸
- 目標：全屏共用少數軸線
- 步驟：畫左/右軸→元素貼軸→查游離
- 過關：游離元素≤2個，軸線≤4條
- 垃圾故障：每件置中、邊緣參差
- 重做規則：選一主軸全部重貼

### 006 大小階梯
- 目標：字級/元件成比例階
- 步驟：定1.25倍階梯→套標題/正文/註
- 過關：相鄰級差≥20%，總級數≤5
- 垃圾故障：12/13/14px混用無階
- 重做規則：砍至4級重套

### 007 對比預算
- 目標：高對比只花在關鍵
- 步驟：盤點亮色面積→限主行動+警示
- 過關：高飽和面積≤10%畫面
- 垃圾故障：全屏霓虹、處處發光
- 重做規則：降飽和至剩2處

### 008 閱讀路徑
- 目標：眼動有先後次序
- 步驟：標1-2-3落點→調位置/大小
- 過關：3人視線次序與設計一致≥2人
- 垃圾故障：落點跳躍、右下先被看
- 重做規則：按Z/F路徑重排

### 009 密度分區
- 目標：忙區與靜區分明
- 步驟：劃高密度區≤1/3→其餘留白
- 過關：留白≥30%，忙區只一處
- 垃圾故障：全屏塞滿、無呼吸
- 重做規則：刪或移走次要資訊

### 010 選中態層級
- 目標：焦點一眼可見
- 步驟：做normal/hover/focus/disabled四態
- 過關：0.5秒辨認焦點，色盲模擬亦可
- 垃圾故障：只變色、與hover混淆
- 重做規則：加形狀/位移/邊框雙通道


## 二、字體 Typography

參考入口（10）：
- https://fontalternatives.com/blog/gaming-fonts-hud-esports-branding/
- https://github.com/xyrces/godot-ecs-gamedev-playbook/blob/HEAD/skills/game_ui_visual_design/SKILL.md
- https://mojolabs.nz/colour-fonts-and-layout-a-minimal-guide-for-non-artists/
- https://mojolabs.nz/making-your-first-usable-ui-as-a-programmer/
- https://madegooddesigns.com/noto-sans-sc-font-pairings/
- https://skills.cat/skills/luckyjimlu/professional-cpp-learning/ppt-chinese-fonts
- https://deepwiki.com/wy-luke/Unity-TextMeshPro-Chinese-Characters-Set/4-base-font:-noto-sans-sc
- https://fezzik.dev/simvx/simvx/src/branch/main/docs/core/fonts.md
- https://www.anglia.com.hk/en/article/chinese-english-font-ai-parsing/
- https://antahonist.itch.io/kettlebell-chunky-pixel-font

### 011 雙字體上限
- 目標：標題+正文各一
- 步驟：選display/body→全屏套用→查例外
- 過關：字體家族≤2，例外0
- 垃圾故障：每屏換字體
- 重做規則：刪至2款重套

### 012 中文正文底線
- 目標：繁中可讀不糊
- 步驟：Noto Sans TC測14/16/18px→遠距讀
- 過關：1080p正文≥16px，3米可讀
- 垃圾故障：細筆畫書法字做正文
- 重做規則：換黑體、加粗一級

### 013 數字等寬
- 目標：計數不跳動
- 步驟：開tabular→跑0-999計數錄影
- 過關：數字寬度變化0px
- 垃圾故障：1與8寬差致版面抖
- 重做規則：換等寬數字字體

### 014 0O1l分辨
- 目標：易混字元可辨
- 步驟：排0O1lI→小尺寸盲測
- 過關：12px下辨認正確率≥95%
- 垃圾故障：0/O同形
- 重做規則：換斜線0/帶腳1字體

### 015 行長控制
- 目標：一行不疲勞
- 步驟：量字數/行→收窄文字欄
- 過關：中文≤28字/行，英文≤65字元
- 垃圾故障：全寬長句橫掃
- 重做規則：限寬、斷句重排

### 016 行距節奏
- 目標：段落透氣
- 步驟：行高1.4-1.6→段距=行高
- 過關：行高/字級介乎1.4-1.6
- 垃圾故障：行距1.0黏連
- 重做規則：只調行高重測

### 017 字重階梯
- 目標：粗細即層級
- 步驟：定400/600/800三檔→套用
- 過關：字重檔≤3且用途固定
- 垃圾故障：隨意加粗、全屏粗體
- 重做規則：建字重表重套

### 018 描邊克制
- 目標：描邊救讀不糊字
- 步驟：描邊0/1/2px對比→忙背景測
- 過關：描邊≤字級1/12且筆畫不黏
- 垃圾故障：粗黑邊吞筆畫
- 重做規則：減描邊加底板

### 019 全大寫禁區
- 目標：長文不用全大寫
- 步驟：查英文標籤→改sentence case
- 過關：全大寫僅≤3字短標
- 垃圾故障：整段ALL CAPS
- 重做規則：改大小寫重排

### 020 缺字檢查
- 目標：無豆腐框
- 步驟：跑常用字+標點+符號表→截圖
- 過關：缺字0，fallback不跳版
- 垃圾故障：□□、字體混雜
- 重做規則：補字集/換fallback序


## 三、圖標剪影 Icon Silhouette

參考入口（10）：
- https://blog.makko.ai/item-icons-that-read-small/
- https://icora.io/blog/how-to-make-game-icons
- https://blog.makko.ai/game-icons-that-read-small/
- https://www.magicboat.net/mobile/en/blog/midjourney-game-item-icon-prompts
- https://pngnix.com/guide.php?g=game-icon-readability-checklist
- https://github.com/blackdogii/physmaker-skill/blob/HEAD/UI-quick/references/kenney-ui-packs.md
- https://paistra.com/assets/collections/free-game-ui-assets
- https://www.threads.com/@kenney_nl/post/Dg7hWe2iFGC
- https://huggingface.co/datasets/90nili/sina-game-library
- https://blog.bloxshot.gg/game-ui-assets

### 021 純黑剪影
- 目標：黑影即認物
- 步驟：填純黑→縮32px→盲認
- 過關：10圖標認對≥8
- 垃圾故障：靠顏色/細節才認得
- 重做規則：誇張外形重畫

### 022 32px實尺寸
- 目標：在真尺寸驗收
- 步驟：放hotbar真尺寸→截圖判讀
- 過關：32px下0.3秒認對≥80%
- 垃圾故障：只看512px大圖
- 重做規則：縮小後改形不加細節

### 023 一圖一特徵
- 目標：只放大命名特徵
- 步驟：圈定義特徵→放大1.5倍→刪次要
- 過關：特徵面積≥圖標25%
- 垃圾故障：細節均勻、無主特徵
- 重做規則：刪至剩一特徵

### 024 同族異形
- 目標：同類靠外形分
- 步驟：並排同族→改輪廓差異
- 過關：灰階下同族互辨≥90%
- 垃圾故障：只換顏色分藥水
- 重做規則：改瓶形/高矮重做

### 025 對角構圖
- 目標：長物用盡方格
- 步驟：武器轉30-45°→留8%邊距
- 過關：佔格70-85%，不觸邊
- 垃圾故障：直立細線、觸邊裁切
- 重做規則：旋轉+縮放重放

### 026 明暗三段
- 目標：亮中暗俱全
- 步驟：查直方圖→補高光/暗邊
- 過關：三段value齊全，灰階可讀
- 垃圾故障：全中灰糊成團
- 重做規則：拉開value不加色

### 027 描邊分離
- 目標：與格底分開
- 步驟：加1-2px暗邊/亮緣→測各格態
- 過關：空/選/稀有底皆對比≥3:1
- 垃圾故障：融入底色
- 重做規則：加邊或改底明暗

### 028 角度統一
- 目標：全套同一視角
- 步驟：定3/4或正視→逐圖校正
- 過關：角度偏差目測≤10°
- 垃圾故障：每圖角度亂跳
- 重做規則：重繪偏離者

### 029 光向統一
- 目標：光源一致
- 步驟：標高光位→統一左上
- 過關：高光象限全套一致
- 垃圾故障：光向各異像拼貼
- 重做規則：翻轉/重打光

### 030 無字圖標
- 目標：圖標內不放字
- 步驟：查字母/數字/符文→移除
- 過關：48px下無需讀字
- 垃圾故障：小字消失又礙本地化
- 重做規則：以形代字重畫


## 四、HUD

參考入口（10）：
- https://gdad.wiki/wiki/game-design/systems-design/game-interface-types
- https://subscription.packtpub.com/book/game-development/9781787125520/1/ch01lvl1sec03/four-game-interface-types
- https://www.gamedeveloper.com/design/user-interface-design-in-video-games
- https://tvtropes.org/pmwiki/pmwiki.php/Main/DiegeticInterface?from=Main.JustifiedInterface
- https://datafield.dev/video-game-design/part-07/chapter-29/case-study-01.html
- https://diegetic-ui-9cef51.webflow.io/case-studies/dead-space
- https://nexplained.com/games/dead-space/lore/what-is-the-rig/
- https://abstractopedia.org/domain-specific/diegesis/
- http://www.yorku.ca/mack/ieee_gem2015.pdf
- https://buildwithaitoday.com/track/godot/learn/godot-ui-hud

### 031 常駐預算
- 目標：常駐只留生死資訊
- 步驟：列決策→非常駐移入選單
- 過關：常駐≤5元素，佔屏≤20%
- 垃圾故障：debug資訊全上屏
- 重做規則：逐件問決策價值刪減

### 032 中央淨空
- 目標：中央留給戰鬥
- 步驟：畫中央50%區→移走HUD
- 過關：中央區HUD遮擋0
- 垃圾故障：血條/提示壓準星
- 重做規則：移至邊角重測

### 033 血量雙讀
- 目標：條+數互補
- 步驟：血條加數字/分段→受擊測
- 過關：0.5秒判讀剩餘±10%
- 垃圾故障：只有顏色無量感
- 重做規則：加分段刻度

### 034 彈藥決策
- 目標：換彈時機一眼明
- 步驟：彈數放大低彈變色+形
- 過關：低彈警示0.3秒察覺
- 垃圾故障：小字藏角落
- 重做規則：放大+閃爍上限2次

### 035 受擊方向
- 目標：知攻擊來自何方
- 步驟：加方向弧→四方受擊測
- 過關：方向判讀正確≥90%
- 垃圾故障：全屏紅閃無方向
- 重做規則：加弧形指示重測

### 036 冷卻讀秒
- 目標：技能何時可用
- 步驟：扇形掃+數字→實測等待
- 過關：誤按冷卻中技能≤1/10次
- 垃圾故障：只變灰不知多久
- 重做規則：加掃描/秒數

### 037 狀態圖標列
- 目標：buff/debuff可掃
- 步驟：限列長→到期閃爍→排序
- 過關：同時顯示≤8，餘摺疊
- 垃圾故障：圖標排滿屏邊
- 重做規則：摺疊次要、限時優先

### 038 目標追蹤輕量
- 目標：追蹤不搶戲
- 步驟：只留標題+1目標→距離可選
- 過關：追蹤區≤3行
- 垃圾故障：任務全文常駐
- 重做規則：縮至一行+箭頭

### 039 情境顯隱
- 目標：不用時淡出
- 步驟：閒置3秒淡至30%→變化喚回
- 過關：淡出後變化0.2秒喚回
- 垃圾故障：永遠全亮搶眼
- 重做規則：加淡出/喚回規則

### 040 世界內HUD
- 目標：試diegetic一元素
- 步驟：血/彈移至角色/武器→可讀測
- 過關：不看角落判讀正確≥80%
- 垃圾故障：為沉浸犧牲可讀
- 重做規則：保留角落備援數字


## 五、選單 Menu

參考入口（10）：
- https://androidexperto.com/best-video-game-menus/
- https://abratabia.com/game-ui-design/game-menus.php
- https://www.partii.games/docs/build/game-ui
- https://www.wandr.studio/blog/game-menu-design
- https://gamedevsuperpowers.com/lessons/controller-menus/
- https://regiellis.github.io/godot-mcp-go/docs/guides/menus-settings/
- https://rookspirestudio.com/blog-gamepad-navigation-umg-ue5
- https://trungcaolenam.itch.io/ui-menu-kit-for-godot-4?utm_source=shop&utm_medium=site&utm_campaign=godot-ui-menu-kit
- https://designbycurio.com/learn/persona-5-phantom-thieves-ui-2016
- https://readmedium.com/is-persona-5s-ui-a-hit-or-a-miss-077c8dd94d43

### 041 繼續置頂
- 目標：回遊戲一鍵到
- 步驟：Continue置首+預設焦點→計時
- 過關：開機至續玩≤2次輸入
- 垃圾故障：繼續藏子選單
- 重做規則：移至首位重測

### 042 主選單瘦身
- 目標：首屏不塞滿
- 步驟：選項砍至≤5→次要入子層
- 過關：首屏選項≤5
- 垃圾故障：9項平鋪首屏
- 重做規則：分組摺疊

### 043 焦點永存
- 目標：手把永遠知在哪
- 步驟：開屏grab focus→逐屏查
- 過關：任一屏焦點恰1個可見
- 垃圾故障：開屏無高亮
- 重做規則：補預設焦點

### 044 返回一層
- 目標：返回只退一層
- 步驟：三層深逐次返回→查焦點回原位
- 過關：每次退1層且焦點還原
- 垃圾故障：一按回主選單
- 重做規則：建選單棧重做

### 045 暫停即停
- 目標：暫停真暫停
- 步驟：暫停後觀察敵/計時10秒
- 過關：世界狀態變化0
- 垃圾故障：背景繼續跑
- 重做規則：停process/計時

### 046 設定分組
- 目標：設定找得到
- 步驟：分音/畫/操作→計時找指定項
- 過關：找任一項≤10秒
- 垃圾故障：一長列無分組
- 重做規則：分頁+搜尋

### 047 危險確認
- 目標：刪檔有煞車
- 步驟：刪/覆寫加確認→預設安全選項
- 過關：誤刪需≥2步且預設取消
- 垃圾故障：一按即刪
- 重做規則：加確認、預設否

### 048 按鍵提示跟隨
- 目標：提示隨裝置變
- 步驟：切鍵盤/手把→查提示圖標
- 過關：切換1秒內提示更新
- 垃圾故障：手把顯示鍵盤鍵
- 重做規則：依最後裝置切換

### 049 載入有回饋
- 目標：按下即有反應
- 步驟：點擊計時→spinner/進度
- 過關：回饋出現≤150ms
- 垃圾故障：按下無反應以為死機
- 重做規則：加即時狀態

### 050 轉場克制
- 目標：轉場不拖戲
- 步驟：量轉場時長→可跳過
- 過關：轉場≤400ms且可打斷
- 垃圾故障：長動畫鎖輸入
- 重做規則：縮短/允許跳過


## 六、背包／商店 Inventory/Shop

參考入口（10）：
- https://uitoolbox.magikorp.com/docs/inventory
- https://github.com/stingingt/codex.godot-rpg/blob/HEAD/docs/Inventory_Equipment_Itemization_Loot_Agent_Instructions.md
- https://www.fab.com/listings/f123bcfa-75cc-4cc2-83ee-3df1a048e6c3
- https://abratabia.com/game-ui-design/inventory-ui.php
- https://fogspire.github.io/Folio/docs/tutorials/item_tooltip.html
- https://interfacelineage.com/rpg-inventory-grid
- https://medium.com/@superscott597/diablo-inventory-ui-fan-redesign-figma-principle-ue4-part-ii-3ba681e2bdf0
- https://gamedevartisan.com/game-design/modern-games-feature-study/feature-study-d4-inventory
- https://di.diablowiki.net/index.php?title=Inventory&veaction=edit&section=7&mobileaction=toggle_view_desktop
- https://blog.bloxshot.gg/free-game-icons

### 051 格網掃描
- 目標：一眼找目標物
- 步驟：60格放目標→計時尋找
- 過關：找到指定物≤3秒
- 垃圾故障：圖標相近無分類
- 重做規則：分頁/篩選/排序

### 052 比較差值
- 目標：換裝決策即時
- 步驟：顯示±差值+箭頭→盲選
- 過關：選更強裝正確率≥95%
- 垃圾故障：只列絕對值要心算
- 重做規則：加delta雙通道

### 053 稀有度雙碼
- 目標：稀有不只靠色
- 步驟：色+邊框/點數→灰階測
- 過關：灰階分級正確≥90%
- 垃圾故障：紫金色盲難分
- 重做規則：加pip/邊形

### 054 詳情分層
- 目標：詳情有先後
- 步驟：名/型/主屬/特效/風味分段
- 過關：主屬3秒內找到
- 垃圾故障：屬性牆無段落
- 重做規則：分段+主屬放大

### 055 篩選可達
- 目標：篩選不是裝飾
- 步驟：手把操作篩選→計步數
- 過關：開啟篩選≤2步
- 垃圾故障：藏肩鍵子選單深處
- 重做規則：移至一級操作

### 056 堆疊數量
- 目標：數量不遮圖標
- 步驟：數量角標定位→小格測
- 過關：數量可讀且遮圖≤15%
- 垃圾故障：數字壓圖標中心
- 重做規則：移角+底板

### 057 商店價格清
- 目標：買得起一眼明
- 步驟：價/持有/差額並列→測判讀
- 過關：判讀買得起正確100%
- 垃圾故障：價錢小、貨幣混
- 重做規則：放大價、標差額

### 058 誤賣防護
- 目標：賣錯可挽回
- 步驟：賣出加回購/確認稀有
- 過關：稀有誤賣可1步挽回
- 垃圾故障：一按賣光
- 重做規則：加回購清單

### 059 負重預警
- 目標：超重提前知
- 步驟：負重條+將超提示→拾取測
- 過關：超重前有明確預警
- 垃圾故障：拾不起才知
- 重做規則：加預覽增重

### 060 空狀態
- 目標：空格有意義
- 步驟：空背包/無結果做空態文案
- 過關：空態說明下一步行動
- 垃圾故障：一片空白以為bug
- 重做規則：加引導文案/圖


## 七、地圖／任務 Map/Quest

參考入口（10）：
- https://brunodelorence.com/components/quest-log
- https://www.nexusmods.com/gothic3/mods/132
- https://gridwright.store/blog/book-journal-ui-quest-log-bestiary-page-turns
- https://www.nexusmods.com/morrowind/mods/60662/
- https://wook-dev.itch.io/hudsmith-quest-journal
- https://www.fab.com/listings/ea29d280-0f89-4ed0-82ea-bf6424ce186f
- https://piplop.com/docs/navigation
- https://kibbitz.itch.io/minimap-waypoint-kit
- https://www.fab.com/listings/6a345708-1261-4ba5-8a00-348e6da44fd6
- https://www.rachelsharonbooth.com/game-analysis-elden-ring

### 061 標記分型
- 目標：標記形狀分義
- 步驟：主/支/商/危各一形→盲認
- 過關：不看圖例認對≥80%
- 垃圾故障：全是同色圓點
- 重做規則：形+色雙碼

### 062 圖例可查
- 目標：圖例一鍵到
- 步驟：開圖例計步→對照標記
- 過關：≤2步開圖例
- 垃圾故障：圖例藏設定深處
- 重做規則：地圖內直達

### 063 追蹤唯一
- 目標：同時只追一主目標
- 步驟：切換追蹤→查箭頭/距離
- 過關：箭頭目標與選定一致100%
- 垃圾故障：多箭頭亂指
- 重做規則：限一追蹤

### 064 距離誠實
- 目標：距離/方向可信
- 步驟：移動測距離更新→邊緣箭頭
- 過關：距離誤差≤5%，離屏有箭
- 垃圾故障：箭頭指向錯誤
- 重做規則：修座標/邊緣夾取

### 065 任務分層
- 目標：主支一目了然
- 步驟：主/支/完成分頁→找任務計時
- 過關：找指定任務≤5秒
- 垃圾故障：全混一列
- 重做規則：分頁+狀態色形

### 066 目標清單
- 目標：目標可勾選
- 步驟：目標拆行+計數7/10→更新測
- 過關：進度變化即時可見
- 垃圾故障：段落描述無計數
- 重做規則：拆行加計數

### 067 地圖縮放
- 目標：縮放不迷路
- 步驟：縮放三級→標記聚合/展開
- 過關：任一級標記不重疊糊團
- 垃圾故障：縮小標記疊死
- 重做規則：聚合/隱次要

### 068 未探索區
- 目標：迷霧有邊界感
- 步驟：未開區霧+已開清晰→判讀
- 過關：已/未探索分辨100%
- 垃圾故障：全圖一色不知去過
- 重做規則：加霧邊/色差

### 069 自訂標記
- 目標：玩家可留記號
- 步驟：放/改/刪標記→重開驗存
- 過關：標記持久且可刪
- 垃圾故障：只能看不能標
- 重做規則：加自訂標記

### 070 無標記模式
- 目標：關標記仍可玩
- 步驟：關全部標記→靠地標導航測
- 過關：可達目標且不靠箭頭
- 垃圾故障：關了即迷路無線索
- 重做規則：加地標/方向提示


## 八、對話 Dialogue

參考入口（10）：
- https://github.com/saschb2b/mega-man-battle-network-cyberworld-endless/blob/HEAD/.claude/skills/game-design/references/interface/dialogue.md
- https://aigamedev.ai/tutorials/game-dialogue-box-design/
- https://skillmd.com/skills/acpdk/dialogue-writing
- https://dclink.io/how-to-make-subtitles-readable/
- https://origozero.ai/worlds/a734d410-446a-4459-b23d-f4ae1bfc82f0/code?ref=2dc868ecf0a6981da228790c5636c5c68dcbcf52bf0e41e48d6c9b4b2da4abad&path=packages%2FvnReader.package%2Fvn-reader-text-box-backlog-saves.guide%2Fguide.md
- https://nsgo.dev/game/docs/vn/
- https://agentarea.ai/skills/ruwwww-agent-skills-agents-skills-visual-novel/
- https://neomule.com/nodes/41574
- https://github.com/Kharisdestianmaulana-hub/blanc-engine
- https://docs.xbox.com/build/game-principles/accessibility/page/page-105-speakers-videos-presentations

### 071 一框一意
- 目標：一框只講一件事
- 步驟：長白拆框→每框≤3行
- 過關：每框≤3行、≤60中文字
- 垃圾故障：整屏文字牆
- 重做規則：拆框重排

### 072 說話者明示
- 目標：知誰在說話
- 步驟：名牌+頭像/色→多人場測
- 過關：歸屬判讀正確100%
- 垃圾故障：無名牌靠猜
- 重做規則：加名牌

### 073 打字可控
- 目標：速度玩家作主
- 步驟：設速度/即時→首按補全次按進
- 過關：首按補全、次按推進無誤跳
- 垃圾故障：計時自動跳過
- 重做規則：改手動推進

### 074 選項不騙人
- 目標：選項即將說的話
- 步驟：選項與實際台詞對照
- 過關：語氣/內容落差0
- 垃圾故障：選溫和說出狠話
- 重做規則：改選項文案貼台詞

### 075 選項後果預告
- 目標：重大後果有提示
- 步驟：不可逆選項加圖標/提示
- 過關：不可逆項100%有標記
- 垃圾故障：選完才知鎖死
- 重做規則：加警示標記

### 076 回看記錄
- 目標：錯過可重讀
- 步驟：開backlog→找上一句計時
- 過關：≤5秒找到指定句
- 垃圾故障：無記錄錯過即失
- 重做規則：加歷史記錄

### 077 跳過有界
- 目標：跳過停在未讀/選項
- 步驟：skip已讀→遇未讀/選項停
- 過關：停點正確100%
- 垃圾故障：跳過新劇情
- 重做規則：限跳已讀

### 078 字幕底板
- 目標：字幕忙背景可讀
- 步驟：底板透明度可調→亮場測
- 過關：對比≥4.5:1
- 垃圾故障：白字壓雪地消失
- 重做規則：加底板/描邊

### 079 表情同步
- 目標：臉與台詞一致
- 步驟：逐句查表情→標不一致
- 過關：不一致句0
- 垃圾故障：笑臉說喪事
- 重做規則：換表情對句

### 080 旁白區分
- 目標：旁白與對白分形
- 步驟：旁白斜/置中/無名牌→判讀
- 過關：旁白/對白分辨100%
- 垃圾故障：同式混排
- 重做規則：分樣式重排


## 九、無障礙 Accessibility

參考入口（10）：
- https://unity.com/blog/video-game-accessibility-basics
- https://appscale.blog/en/blog/game-accessibility-subtitles-colourblind-remapping-one-handed-2026
- https://datafield.dev/video-game-design/appendices/appendix-i-accessibility-checklist.html
- https://github.com/mikechy/dark-matter-marketplace/blob/HEAD/plugins/game-dev/skills/accessibility-design/SKILL.md
- https://docs.xbox.com/build/game-principles/accessibility/xag-102-contrast
- https://playtested.guide/make-games/guides/ui-ux-for-games/
- https://docs.xbox.com/publishing/game-publishing/concepts/metadata-accessibility
- https://learn.microsoft.com/en-gb/xbox/accessibility/xbox-accessibility-guidelines/102
- https://gameaccessibilityguidelines.com/full-list/
- https://skills.lc/sureserverman/coder-plugins/sureserverman-coder-plugins-game-dev-skills-game-accessibility-audit-skill-md

### 081 對比底線
- 目標：文字對比達標
- 步驟：量測正文/大字對比→修正
- 過關：正文≥4.5:1，大字≥3:1
- 垃圾故障：灰字壓灰底
- 重做規則：調明暗至達標

### 082 不只靠色
- 目標：色盲可辨
- 步驟：色盲模擬三型→查關鍵資訊
- 過關：三型下關鍵分辨≥90%
- 垃圾故障：紅綠分敵我
- 重做規則：加形/標籤/位置

### 083 字級可放大
- 目標：放大不爆版
- 步驟：字級100/150/200%逐測
- 過關：200%無遮擋/截斷
- 垃圾故障：放大即重疊
- 重做規則：容器自適應重排

### 084 字幕預設開
- 目標：開場不錯過
- 步驟：新檔開場查字幕→設定可達
- 過關：字幕預設開或開場前可設
- 垃圾故障：過場後才找到設定
- 重做規則：前置字幕設定

### 085 字幕規格
- 目標：行長行數克制
- 步驟：查每幕行數/字數/說話者
- 過關：≤2行、英≤40字元/行、有名
- 垃圾故障：三行長句擠屏
- 重做規則：拆幕重排

### 086 全鍵重綁
- 目標：操作可重綁
- 步驟：逐動作重綁→衝突提示
- 過關：全部動作可綁且存檔
- 垃圾故障：寫死按鍵
- 重做規則：動作抽象化重做

### 087 長按改切換
- 目標：免長按連打
- 步驟：長按/連打改toggle選項→實測
- 過關：可切換且功能等價
- 垃圾故障：必須狂按
- 重做規則：加toggle/輔助

### 088 減少動態
- 目標：暈動可減
- 步驟：關震屏/閃爍/視差→實測
- 過關：關後相關動效0
- 垃圾故障：強制震屏閃光
- 重做規則：加減少動態開關

### 089 高對比模式
- 目標：一鍵高對比
- 步驟：開高對比量測全UI
- 過關：全元素≥7:1
- 垃圾故障：只有文字變色
- 重做規則：全UI套高對比主題

### 090 觸控目標
- 目標：手指點得準
- 步驟：量按鈕尺寸/間距→實機點
- 過關：目標≥44px且間距≥8px
- 垃圾故障：小按鈕擠一起誤觸
- 重做規則：放大/拉距


## 十、去AI味 De-AI Look

參考入口（10）：
- https://www.skillsdirectory.com/skills/claudiusararu-no-ai-slop
- https://skillmd.com/skills/iankiku/design
- https://www.skillsdirectory.com/skills/brandonavant-design-enforcement
- https://wiki.kevinliu.studio/wiki/skills/engineering/frontend-design-taste
- https://github.com/eneryleen/ai-web-design-codex/blob/HEAD/07-aesthetics-and-trends/avoiding-generic-ai-aesthetics.md
- https://skills.cat/skills/munyon-canyon/monaco/anti-ai-slop
- https://dev.to/james_anderson_h/the-purple-gradient-problem-why-ai-ui-all-looks-alike-and-how-to-fix-it-3j65
- https://github.com/kartiklabhshetwar/better-shot/blob/HEAD/.agents/skills/design-anti-slop/patterns/visual.md
- https://designbycurio.com/learn/hades-underworld-supergiant-2020
- https://teemo.dev/game-design/hades/systems/ux-ui-and-accessibility/

### 091 禁紫漸變
- 目標：不用預設紫藍漸變
- 步驟：查全屏漸變→改世界色
- 過關：紫藍漸變面積0
- 垃圾故障：標題/按鈕紫漸變
- 重做規則：改單色/世界材質色

### 092 材質先行
- 目標：UI有世界材質
- 步驟：定材質詞表→套面板/邊框
- 過關：面板可答材質來源
- 垃圾故障：玻璃擬態無理由
- 重做規則：以紙/石/金屬重做

### 093 圓角有別
- 目標：圓角不全同
- 步驟：定圓角階→分元件套
- 過關：圓角檔≥2且有規則
- 垃圾故障：全屏rounded-16
- 重做規則：按元件分檔

### 094 卡片去重
- 目標：不卡套卡
- 步驟：數嵌套層→拆至≤2層
- 過關：嵌套≤2層
- 垃圾故障：卡中卡中卡
- 重做規則：刪內卡改間距分組

### 095 字體有觀點
- 目標：標題字有性格
- 步驟：換display字→與世界對照
- 過關：遮logo仍認得出遊戲
- 垃圾故障：全屏預設無襯線
- 重做規則：選有時代感標題字

### 096 色彩有理由
- 目標：每色可答意義
- 步驟：列色表寫用途→刪無義色
- 過關：每色用途可述，色≤6
- 垃圾故障：彩虹強調色
- 重做規則：砍至主+輔+警示

### 097 不對稱構圖
- 目標：破置中模板
- 步驟：主視覺偏置→留白造張力
- 過關：非全置中，留白有向
- 垃圾故障：全置中三卡並排
- 重做規則：偏置+大小對比

### 098 手工痕跡
- 目標：有刻意不完美
- 步驟：加紋理/手繪邊/印記→克制量
- 過關：痕跡系統化非隨機噪
- 垃圾故障：全屏光滑塑膠感
- 重做規則：定一種痕跡全套用

### 099 文案去套話
- 目標：不用AI套話
- 步驟：查unlock/elevate類詞→改具體
- 過關：套話詞0，文案指具體物
- 垃圾故障：「開啟你的冒險」空話
- 重做規則：改寫為具體行動

### 100 遮名辨認
- 目標：遮名認得出自家
- 步驟：遮logo截圖→與競品混排盲認
- 過關：盲認自家正確≥80%
- 垃圾故障：與任何手遊無異
- 重做規則：強化一標誌元素


## 十條原則

1. 一屏一主角，其餘降級。
2. 先灰階後顏色，先剪影後細節。
3. 間距分組優先於框線，拒絕框中框。
4. 字體至多兩款，數字等寬，正文夠大。
5. HUD 只留當下決策，中央淨空。
6. 焦點永存、返回一層、危險有煞車。
7. 比較給差值，稀有給雙碼，誤賣可挽回。
8. 標記形色雙碼，追蹤唯一，距離誠實。
9. 一框一意，選項不騙人，錯過可回看。
10. 無障礙是底線不是 DLC；去 AI 味靠材質、色彩理由與遮名辨認。

## 對應遊戲（mapping）

- 暗黑奇幻遊戲：HUD 常駐預算、彈藥決策、受擊方向、背包比較差值、去 AI 味材質先行（墨/紙/金屬），乾淨畫面不解釋系統。
- 體素遊戲THE LAST PSALM：背包/紙娃娃分層、稀有度雙碼、字體有觀點（體素+詩篇）、地圖/任務分層、對話一框一意。
- 開放城市遊戲：中央淨空、情境顯隱、選單瘦身、觸控目標、字幕/提示克制。
- 通用：每新屏先做 001/003/004 三題（主角、灰階、間距），再進細節。

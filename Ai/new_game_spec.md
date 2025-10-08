# 文件目錄

- [一、總則與程式碼規範](#一總則與程式碼規範)
  - [0. 文件說明](#0-文件說明)
  - [1. 專案資料夾結構](#1-專案資料夾結構)
  - [2. CodingStyle](#2-codingstyle)
  - [3. 命名](#3-命名)
  - [4. Legacy](#4-legacy)
  - [5. GameDefine(19)](#5-gamedefine)
  - [6. 遊戲事件(31)](#6-遊戲事件)
  - [7. 監聽事件(41)](#7-監聽事件)

- [二、資源、場景與UI規範](#二資源場景與ui規範)
  - [1. 場景＆Prefab(2)](#1-場景Prefab)
  - [2. GameBar(4)](#2-gamebar)
  - [3. SPIN按鈕 (42)](#3-spin按鈕-91)
  - [5. GameView](#5-gameview)
  - [6. 音樂音效](#6-音樂音效)
  - [11. 過場畫面 loadingView](#11-過場畫面-loadingview)
  - [12. 多語系](#12-多語系)
  - [16. 宣告規範](#16-宣告規範)
  - [18. KMBT...](#18-kmbt)
  - [20. 開場動畫/前導動畫](#20-開場動畫前導動畫)
  - [27. Symbol](#27-symbol)
  - [30. 輪帶層級](#30-輪帶層級)
  - [37. 圖片壓縮紋理](#37-圖片壓縮紋理)
  - [38. 移除不必要資源](#38-移除不必要資源)


- [三、核心遊戲流程與邏輯](#三核心遊戲流程與邏輯)
  - [3. GameMain](#3-gamemain)
  - [8. SlotReel](#8-slotreel)
  - [10. 跑分](#10-跑分)
  - [21. 結算宣告跑分流程](#21-結算宣告跑分流程)
  - [23. Bet](#23-bet)
  - [24. 返回特色遊戲 (從大廳進入)](#24-返回特色遊戲-從大廳進入)
  - [25. 盤面](#25-盤面)
  - [26. JP](#26-jp)
  - [28. 轉盤](#28-轉盤)
  - [29. 特色遊戲注意事項](#29-特色遊戲注意事項)
  - [32. 金流](#32-金流)
  - [35. 短競賽(排行榜)](#35-短競賽排行榜)
  - [36. 遊戲流程](#36-遊戲流程)
  - [39. 收集物品](#39-收集物品)
  - [40. 特色遊戲轉動次數](#40-特色遊戲轉動次數)

- [四、網路封包與資料結構](#四網路封包與資料結構)
  - [17. GameProtocol](#17-GameProtocol)
  - [17. GameStructure](#17-GameStructure)

- [五、開發與測試](#五開發與測試)
  - [13. Debug](#13-debug)
  - [22. 作弊碼](#22-作弊碼)
  - [33. GodHand](#33-godhand)
  - [34. 效能](#34-效能)

---

# 一、總則與程式碼規範


## 開發環境

* CocosCreator 3.8.1
* TypeScript

## 0. 文件說明

* 進品檢之前，請確認所有項目都完成。
* 此文件是動態更新，規格也會隨時因需求調整，因此製作新遊戲時，還是要仔細看過。
* 說明有不清楚，需再補充可以提出來，如有建議也歡迎提出來。
* 後期進品檢回檔請上裝置測試，確認不會發生閃退與卡頓或動畫表演異常問題（太常遇到回檔後才發現裝置問題）。
* 請至少流程全部跑過一輪後，監控有沒有紅字error或黃字warning出現。
* 部分規範與要求都是之前專案發現或遇到的問題，特別提醒部分，則是多次被忽略的地方，故請特別注意。
* 需測試部分，請確實測試。

---


## 1. 專案資料夾結構

```plaintext
GameName/
├── Common/
│   ├── Animation/
│   ├── Fnt/
│   ├── Img/
│   ├── Prefab/
│   ├── Sound/
│   ├── Spine/
│   ├── Particle/
│   └── Material/
│
├── Locale/
│   ├── en/
│   │   ├── Img/
│   │   │   ├── Text/        # 放置語系圖片
│   │   │   └── Paytable/    # 放置賠付表
│   ├── tw/
│   │   ├── Img/
│   │   │   ├── Text/
│   │   │   └── Paytable/
│   └── cn/
│       └── Img/
│           ├── Text/
│           └── Paytable/
│
├── Scene/
│
├── Script/
│
├── Text/
│   ├── cn.json
│   ├── en.json
│   └── tw.json
│
└── Transition/
    ├── config.json
    ├── left.png
    └── right.png
```

### 檢查
* 請注意資料夾層級
* 請注意目錄與檔案大小寫
* 如有多餘目錄檔案請列出


## 2. CodingStyle

### 註解使用

* 宣告變數或函式，使用 `/** 註解內容 */`，如描述說明則可以簡單用 `//`
  - 有 Function 的地方請說明參數用途
  - 較大型的 Callback 前需標註解表明此 Function 在做什麼
  - 每個 Function 皆需註解（包含參數解釋）
  - 每個全域變數皆須註解（有意義的區域變數盡量註解，不強迫）
  - Property 要寫 tooltip
    ```
    @property( {
        displayName: "Position",
        tooltip: "是否同步位置",
    } )
    private m_followPosition: boolean = false;
    ```

### log

* 使用[GAME]，作為遊戲內的關鍵字搜尋，方便除錯。

  ```
  log("[GAME]");
  log("[GAME] 前導動畫播放完畢");
  ```
* 2024.12.04
  請不要使用console.log，配合需求可使用log、error、warn...等。
* 請避免以下寫法，直接印出變數，沒有任何前綴說明

  ```
  log(str);
  ```

### 避免多層三元運算符

* 很漂亮但緊急時刻影響可讀性。
* 例如：
  ```ts
  let lockAnim = isTriggerUnlock ? JPLockAnim.BetUnlock : isUnLock ? "" : lastIsLock ? JPLockAnim.Lock : JPLockAnim.BetLock;
  ```

### if

* 單行 if 請使用大括號並換行。
* 回檔前可以於編輯器按右鍵執行Format Document（VS應有此功能）。
* 範例：

  ```ts
  if (condition) {
      doSomething();
  }
  ```
* 請避免

  ```ts
  if (condition) 
      doSomething();

  if (condition) 
  {
      doSomething();
  }
  ```

  ![示意](./resources/images/image_01.png)

### 分號 (;)

* 每段程式碼結尾請加上分號。
* 雖然可不加，但請整段程式碼統一加或不加，請勿混用。

  ![](./resources/images/image_02.png)

### import

* 禁止從 A 遊戲 import / 引用 B 遊戲的檔案。
* 禁止循環引用，否則可能導致資源未初始化或記憶體洩漏。
  ![](./resources/images/image_03.png)
* 請刪除未使用到的import
* 請協助排序import，遊戲請統一放置下面。
* 相關import請盡可能放置同一行，除非真的過長在進行分行，例如from "cc"。
* 以下有正確與希望避免的範例：

  ```ts
  import { Component, Prefab, _decorator, instantiate, log } from "cc";
  import JokerCoinsBind from "./JokerCoinsBind";
  import { GameBarDefine } from "../../../Script/Game/Platform/GameBar/GameBarDefine";
  import { BonusGamePlay, GamePlay, GAMEPLAY_TYPE, MainGamePlay } from "./JokerCoinsGamePlay";
  import { JokerCoinsStateData } from "./JokerCoinsModel";
  import { CommonSpinnerSpeedConfig } from "../../../Script/Game/Common/SlotSpinner/Utility/CommonSpinnerSpeedConfig";

  import { JokerCoinsSpinStorage } from "./Editor/JokerCoinsSpinStorage";
  import { JokerCoinsEditorGUI } from "./Editor/JokerCoinsEditorGUI";
  import { sp } from "cc";
  import { error } from "cc";
  import { SoundTool } from "./Tool/JokerCoinsTool";
  ```

  ```ts
  import { Component, Prefab, _decorator, instantiate, log, sp, error } from "cc";
  import { GameBarDefine } from "../../../Script/Game/Platform/GameBar/GameBarDefine";
  import { CommonSpinnerSpeedConfig } from "../../../Script/Game/Common/SlotSpinner/Utility/CommonSpinnerSpeedConfig";

  import { BonusGamePlay, GamePlay, GAMEPLAY_TYPE, MainGamePlay } from "./JokerCoinsGamePlay";
  import { JokerCoinsStateData } from "./JokerCoinsModel";
  import JokerCoinsBind from "./JokerCoinsBind";
  import { JokerCoinsSpinStorage } from "./Editor/JokerCoinsSpinStorage";
  import { JokerCoinsEditorGUI } from "./Editor/JokerCoinsEditorGUI";
  import { SoundTool } from "./Tool/JokerCoinsTool";
  ```

### 事件註冊與釋放

* 事件註冊後必須在離開遊戲時釋放
* 養成「有 on 就有 off」的習慣
* 避免多次進出遊戲後事件未釋放而重複觸發

### promise / await

* 禁止使用 `promise / await`
* 後續 debug 不易
* 易與平台事件衝突（時序不同導致 Bug）

### 其他

* **更新日期**：2025/08/13
* **可以詢問人員**：無特定人員
* **相關工具**：檔案命名檢查


### 注意
* 不要使用console.log
* 請檢查log格式


---

---

## 3. 命名

### 檔案命名

* 檔案命名方式主要是[遊戲名]+[類型]，各單字組合開頭大寫，例如 :
  ```
    TwinWinsMain.ts
    TwinWinsGameView.ts
    TwinWinsReel.ts
  ```

### 變數命名

* 變數各單字組合開頭大寫，但最開頭小寫即可，全域變數開頭加 `m_`
  範例：`m_freeGameTimer`
* 區域變數需具有意義，避免僅用 `a / b / i`
  範例：`finalPos`、`currentState`
* 單字母命名僅限用於：
  - `for / while` 迴圈的 index
  - `Array.forEach` 的 index
  - `Array.sort` 的 compare function

### 類別 (class) 或介面 (interface) 命名

* 同檔案命名方式，使用 PascalCase，並在前面冠上 `[遊戲名]`
* 尤其是使用 `@ccclass` 修飾的類別，名稱不能重複，否則編輯器或網頁預覽會報錯
* 範例：

  ```
  BeeSlotGameStage
  XiangShiJPUnlockData
  PandaBabyJPUnlockData
  ```

### Function 和 Method 命名

* 使用 PascalCase
* 範例：

  ```
  ReloadView
  OnBetValueChanged
  ```
* 引擎生命週期方法列為例外

### 靜態成員/靜態常量類/列舉

* 用全大寫單字組合，並以 `_` 做間隔
* 範例：
  ```
  MAX_FREE_GAME_COUNT
  ```
* 可在優化的例子：

  ```ts
  // 前面是Free 後面是Bonus / 變數很難閱讀
  const fgDeclareSpine = JokerCoinsDefine.SPIN_ANIM_NAME.BGDECLARESPINE;
  // 優化後
  const bonusDeclareSpine = JokerCoinsDefine.SPIN_ANIM_NAME.BONUS_DECLARE_SPINE;
  ```

  ```ts
  // 註解調整 / `_` 間隔
  export enum SYMBOL {
    LINK = 0, // LINK
    LINKLION = 1, // LINK(獅)
    LINKEAGLE = 2, // LINK(鷹)
    LINKSNAKE = 3, // LINK(蛇)
    LINKBADGER = 4, // LINK(獾)
  }

  // 優化後
  export enum SYMBOL { 
    LINK = 0,
    /** LINK(獅) */
    LINK_LION = 1,
    /** LINK(鷹) */
    LINK_EAGLE = 2,
    /** LINK(蛇) */
    LINK_SNAKE = 3,
    /** LINK(獾) */
    LINK_BADGER = 4,
  }

  ```

### 魔法數字 (Magic Number)
  
* 在程式碼中，**直接寫死的數字，卻沒有任何語意或註解**，就稱為「魔法數字 (Magic Number)」。  
* 缺點：  
  * 可讀性差（後人不知道數字代表什麼）  
  * 難以維護（修改時容易遺漏）  
  * 測試不直觀（缺乏語意說明）  

* 遊戲程式常見範例  

  * 數值判斷
    ```ts
    if (hp <= 0) {
        this.playerDie();
    }
    ```
    ❌ 魔法數字：`0`  
    ✅ 建議：  
    ```ts
    const MIN_HP = 0;
    if (hp <= MIN_HP) {
        this.playerDie();
    }
    ```
  ---

  * 遊戲規則數值
    ```ts
    if (betAmount > 5000) {
        this.unlockJackpot();
    }
    ```
    ❌ 魔法數字：`5000`  
    ✅ 建議：  
    ```ts
    const JACKPOT_UNLOCK_THRESHOLD = 5000;
    if (betAmount > JACKPOT_UNLOCK_THRESHOLD) {
        this.unlockJackpot();
    }
    ```
    ---

  * 陣列/迴圈數量
    ```ts
    for (let i = 0; i < 5; i++) {
        this.spawnEnemy();
    }
    ```
    ❌ 魔法數字：`5`  
    ✅ 建議：  
    ```ts
    const ENEMY_COUNT_STAGE1 = 5;
    for (let i = 0; i < ENEMY_COUNT_STAGE1; i++) {
        this.spawnEnemy();
    }
    ```
    ---


  * 機率值
    ```ts
    if (Math.random() < 0.05) {
        this.dropRareItem();
    }
    ```
    ❌ 魔法數字：`0.05`  
    ✅ 建議：  
    ```ts
    const RARE_ITEM_DROP_RATE = 0.05;
    if (Math.random() < RARE_ITEM_DROP_RATE) {
        this.dropRareItem();
    }
  ```

  
### 其他

* **更新日期**：2025/08/13
* **可以詢問人員**：無特定人員
* **相關工具**：檔案命名檢查


### 注意
* 變數命名是否合適
*

---
---

## 4. Legacy

* 不能使用Legacy底下任何東西

---
---

## 5. GameDefine

`[遊戲名稱]Define.ts`

### 規範

* 註解越詳細越好。
* 常進行參數調整的統一放置於此。
  * 遊戲版本號
  * Symbol 定義
  * 速度輪帶設定值
  * 輪帶權重
  * 音樂音效

### 其他

* **更新日期**：2025/08/13
* **可以詢問人員**：無特定人員
* **相關工具**：檔案命名檢查

---
---

## 6. 遊戲事件

* 所有事件請正確埋點
* 可在金手指檢查遊戲事件時機是否正確

### GAME_START
* 第一次進入 Idle 狀態(前) and 前導動畫後，只送一次 (返回遊戲也須發送)
* `Dispatcher.Shared.Dispatch(EventDefine.GAME.GAME_START)`

### ENTER_IDLE
* 機台進入 IDLE 狀態 (可以下一次Spin)
* `Dispatcher.Shared.Dispatch(EventDefine.GAME.ENTER_IDLE)`

### SPIN_START
* 按下 SPIN 按鈕
* `Dispatcher.Shared.Dispatch(EventDefine.GAME.SPIN_START)`

### SPIN_WILL_FINISH, [這局停輪後是否會進入 Free Game 或 Bonus Game]
* 收到 Server 停輪回應的時候發送即將停輪的事件，並帶入參數通知本局是否將進入 Free Game 或 Bonus Game
* `Dispatcher.Shared.Dispatch(EventDefine.GAME.SPIN_WILL_FINISH, [這局停輪後是否會進入 Free Game 或 Bonus Game])`

### SPIN_FINISH
* 停輪後檢查有無大獎特效結束後 (不管 MG, FG, BG)
* `Dispatcher.Shared.Dispatch(EventDefine.GAME.SPIN_FINISH)`

### ENTER_FREE_GAME
* 遊戲進入 FreeGame (斷線重連回 FreeGame 也要發)，宣告面板(按下btn後)
* `Dispatcher.Shared.Dispatch(EventDefine.GAME.ENTER_FREE_GAME)`

### LEAVE_FREE_GAME
* 遊戲離開 FreeGame，宣告面板(按下btn後)，且在 GameStage.FeatureGameEnd(data) 之前
* `Dispatcher.Shared.Dispatch(EventDefine.Game.LEAVE_FREE_GAME);`

### ENTER_BONUS_GAME
* 遊戲進入 BonusGame (斷線重連回 BonusGame 也要發)，宣告面板(按下btn後)
* `Dispatcher.Shared.Dispatch(EventDefine.Game.LEAVE_BONUS_GAME);`

### LEAVE_BONUS_GAME
* 遊戲離開 BonusGame，宣告面板(按下btn後)，且在 GameStage.FeatureGameEnd(data) 之前
* `Dispatcher.Shared.Dispatch(EventDefine.Game.LEAVE_BONUS_GAME);`

### LINES_OF_A_KIND
* 停輪後若有中 5 連線或 6 連線時發送
* `Dispatcher.Shared.Dispatch(EventDefine.Game.LINES_OF_A_KIND);`

### LEAVE_FEATURE_TO_MAIN_IDLE
* 離開 FreeGame 或 BonusGame 後 回到 MainGame 的IDLE(要準備開始MainGame了)
* `Dispatcher.Shared.Dispatch(EventDefine.Game.LEAVE_FEATURE_TO_MAIN_IDLE);`

### CURRENCY_UPDATE_BY_BET
* Spin時呼叫

### CURRENCY_UPDATE_BY_REWARD
* 財產結算給獎
* `Dispatcher.Shared.Dispatch( EventDefine.GAME.CURRENCY_UPDATE_BY_REWARD, totalWin );`

### CURRENCY_REVERT_BY_BET
* 恢復BET
* `Dispatcher.Shared.Dispatch(EventDefine.GAME.CURRENCY_REVERT_BY_BET, this.m_bet);`

### SPIN_INVALID
* 無效的spin
* `EventDefine.GAME.SPIN_INVALID`


---

## 7. Spine監聽事件
* 2025.06.27
* setCompleteListener 請改用 setTrackCompleteListener 並請在正確時機移除監聽
* 當Spine動畫複雜時，容易導致監聽誤移，導致流程卡住。
* 如有特殊情況可以提出討論


---
---
---

# 二、資源、場景與UI規範

## 1. 場景＆Prefab

### 層級控制
* 從 Canvas 算第一層，Script 獨自一個存放節點
* 場景上的只有Script可以掛載腳本，其餘有特殊狀況請提出
* 一開始製作時，層級應控制在四層內  
* 請不要沿用遊戲升版時的做法，要考慮未來維護的方便性
* 層級命名與分類請盡量統一，但需注意是否綁定動畫或Prefab
* 背景或輪帶可以拆分可以拆分清楚（根據遊戲畫面決定
* 有特殊情況難以拆分可提出討論  

  ![](./resources/images/image_04.png)

### 場景設定
* 2024.11.22
* skyBox 未取消，會導致遊戲一開始載入 4MB 大圖但未使用  
* 請在場景設定中取消未使用的 skyBox
* 相關設定如示意圖

  ![](./resources/images/image_05.png)

### Prefab
* 場景上的物件應與 Prefab 保持同步（除非需特製）  
* 非一開始需要用到的 Prefab，請在第一次使用時由程式碼建立  
  * 場景可先掛載父元件預處理層級與位置，例如：特色遊戲的宣告

### 初始值
* 所有場景或 Prefab 畫面，預設值需從「0」顯示，尤其是與金流相關的數值  
* 避免錯誤時預設畫面讓玩家誤以為是實際獲得金額  
* 範例：
  * JP 面板金額
  * 結算或 JP 宣告金額  
* 可用 `000,000,000K` 對位處理，但不要用大於 0 的數字當預設值  
* 美術需求時請企劃注意此項目，前端為最後把關者

  ![](./resources/images/image_06.png)


### 可視性
- 非一開始場景需顯示的節點，請在場景或 Prefab 預設隱藏  
- 即使場景預設為隱藏，仍需在程式碼初始化或需要的階段再次隱藏或打開可視性
- 過往經驗：
 - 部分升版遊戲結算宣告或開場宣告已先被拉到場景，可視性又沒關閉，要調整其他場景元件，需先隱藏才能編輯地下的相關圖層，結果編輯完，忘記將宣告可視性打開，造成遊戲宣告沒跳出
 - 任何人（例如：美術)可能在調整時，勿將可視性打開，如果程式碼有處理，可以預防此問題
 - JP鎖(經典案例)

### 層級控制
* 從 Canvas算第一層，Script獨自一個存放節點
* 場景上的只有Script可以掛載腳本，其餘有特殊狀況請提出
* 一開始製作時，層級應控制在四層內  
* 請不要沿用遊戲升版時的做法，要考慮未來維護的方便性  
* 有特殊情況難以拆分可提出討論  

* 層級命名與分類請盡量每次統一（不同專案）
* 調整時特別注意是否綁定動畫或Prefab
* 背景或輪帶可以拆分的話，請盡量拆分清楚（根據遊戲畫面決定，未強制）
* 移除不必要的節點 / 主要訴求是清楚明瞭好維護

---

## 2. GameBar

### 取得方式

`GamesChief.SlotGame.GameBar;`

### 變數統一命名

`m_gameBar`

### 無需建立

* 不需要加入任何節點(再次加入其他節點會導致GameBar位置不對，手機旋轉時異常)

### 作弊碼

* 請用gameBar內的作弊碼元件

### Pick Game模式
* 2025.06.24
* 點擊判定為『按下』，收到Ack以後就要可以點擊下一個選項，不用等前一個表演完
* 在自動玩模式下，每N秒自動選取一個選項，位置隨機，不要按照順序點，N先設定為5秒
* 玩家『可以』主動點擊盤面，此時維持自動玩狀態，但秒數重算。
* 若不巧發生自動點擊與手動點擊同時出現，只能有一個被點擊 (哪一個都可以)
* Pick Game結束，沒有選的選項可以翻出來給玩家看，可能依遊戲不同，流程略為不同，請與企劃討論。
* 可詢問人員：小賴/耶穌


## 3. SPIN按鈕
* 更新日期：2025.09.01

### 手動SPIN

顯示規則
1.可以SPIN狀態，呈現綠色SPIN
2.SPIN途中且還沒使用快停，呈現紅色STOP
3.SPIN途中已使用快停，呈現壓暗STOP
4.第五輪停輪結束，呈現壓暗STOP
6.停輪結束直到可以SPIN前，應該都是呈現壓暗STOP狀態
跑分途中，應該是呈現壓暗STOP狀態；若該局沒有贏分會從紅色STOP直接轉為綠色SPIN狀態

### 自動玩

按鈕規則
1.長壓出現光圈效果，開啟自動玩時會有些微震動效果
2.MG開啟自動玩，觸發特色，會持續是自動玩狀態，返回MG也是
3.MG開啟自動玩，於特色中關閉自動玩，返回MG會是關閉狀態(判定為FG最後有沒有開啟自動玩，如果在FG中關閉又打開，MG依然是自動玩)
4.MG未開啟自動玩，於特色中開啟自動玩，返回MG會是關閉狀態
5.如果特色結束需要自動關閉自動玩，時機點在特色宣告end播放時，若沒有宣告，則是在要轉換回MG時
(例如：FG才開啟，MG未開啟)

顯示規則
1.開啟時，常駐呈現紅色無限次數狀態，點擊後關閉自動玩，變回『手動SPIN狀態』
2.如果特色結束自動關閉自動玩，會從紅色無限次數狀態直接變成壓暗STOP(不要先把無限次數變成顯示0)

### 返回遊戲 (斷線重連)

正常遊戲，綠色SPIN
宣告階段，無限狀態紅色STOP(宣告需手動點選 點完自動開始玩)
遊戲中階段，無限狀態紅色STOP

---

## 5. GameView

### 檔案命名

遊戲名稱GameView.ts

---

## 6. 音樂音效

### 存取與使用規範
```ts
IGameAudioPlayer.ts
GamesChief.SlotGame.GameAudio

GamesChief.SlotGame.GameAudio.PlaySceneBGM(GameDefine.AUDIO_FILE_PATH.BGM_MG);
GamesChief.SlotGame.GameAudio.PauseSceneBGM();
GamesChief.SlotGame.GameAudio.StopSceneBGM();

GamesChief.SlotGame.GameAudio.Play(GameDefine.AUDIO_FILE_PATH.JP_START);
GamesChief.SlotGame.GameAudio.Stop(this.m_nearWinAudioId);

GamesChief.SlotGame.GameAudio.SetCurrentTime(soundId, skipTime);
```


### 音樂音效類型
* 請注意聲音是定位為音樂與音效，請與企劃確認
* 避免音樂使用音效播放。（除非特殊案例，如有請提出並記錄在此供參考）
* 經驗談：有遊戲音樂卻是使用音效播放模式造成後續流程音樂播放異常

### 避免音效爆音
* 快停時可能多種音效同時播放，容易造成爆音。
 * 同時停輪
 * 同時解鎖
 * 其他同時可能播放的音效(歡迎提供需注意的時機點)

### 停輪後進入特色遊戲
* 如有觸發鈴聲（ㄌㄧㄥ ㄌㄧㄥ ㄌㄧㄥ），要暫停背景音樂

### 規範
* 請統一將定義放置 [遊戲Define.ts]
* 名稱定義請統一大寫
* 音樂請統一加BGM_，音效不用
  ```ts
  BGM_MG
  BGM_FG
  ```
* 請加註解說明播放時機
* 排列方式
  * 音樂請統一放置最前面，音效放在後面
  * 音效可以進一步區分（未強制規定，但如果可以區分可以方便管理）
  ```ts
      Common 共用
      MainGame 只有MG會使用
      FreeGame 只有FG會使用
      BonusGame 只有BG會使用
      JackPot
  ```

### 資源提供時機
* 等遊戲畫面全部完成之後，才會進行音樂音效開立，確定開立之後企劃會先提供文件進行埋點處理。（請洽各企劃）

---

## 11. 過場畫面LoadingView

### 規範與注意
* 圖片類型:請檢查圖片是否使用 `sprite-frame`
* 請與企劃確認文字是否需要`斷行`，以確保各語系的排版與可讀性。

### 擺放位置
* 請特別注意檔名大小寫
* 遊戲資料夾 > Transition > 
  * right.png
  * left.png
  * config.json

### config.json 範例
  ```json
  {
      "lang": {
          "en": {
              "t_l": "左邊上方標題",
              "t_r": "右邊上方標題",
              "c_l": "左邊下方內容",
              "c_r": "右邊下方內容"
          },
          "cn": {
              "t_l": "",
              "t_r": "",
              "c_l": "",
              "c_r": ""
          },
          "tw": {
              "t_l": "",
              "t_r": "",
              "c_l": "",
              "c_r": ""
          }
      }
  }
  ```

### 示意圖

  ![](./resources/images/image_13.png)

### 擺放規則

  ![](./resources/images/image_14.png)


---

## 12. 多語系

### 定義
* LocaleMacro.LANGUAGE.EN
* LocaleMacro.LANGUAGE.CN
* LocaleMacro.LANGUAGE.TW

### 擺放規則
* 請注意大小寫

  ![](./resources/images/image_15.png)

### 文字語系
* Main.ts 的 SlotGameOption 中，AutoLoadLocaleText 設為 true。
* GameMain/SlotGameOption 遊戲設定

### 取得語系文字
* `LocaleText.GetString( key , 遊戲名稱 )`


## 13. 語系圖片/賠付表

### 測試
* 回檔前請確認語系資源是否正常
* 資源測試(規範1)：  
  * 將 `cn` 與 `tw` 資料夾移出專案，確認有無警告或圖檔缺失
  * 測試後再將 `cn` 與 `tw` 資料夾拉回專案
* 對位測試(規範２)：  
  * 可將 `en` 資料夾內的資源替換為 `tw` ／ `cn`  資料夾內容，進行對位檢查

### 注意
* 若語系圖檔僅有`英文（en）`，請先與企劃確認是否為資源缺失  
* 若確定只有 EN 圖檔，請放回 `common` 資料夾（不走多語系流程），視為一般資源圖片
* 網頁平台不提供語系測試，請用IGS提供的裝置版本測試
* 路徑及檔案大小寫請勿寫錯
* PaytablePage請直接使用兩位數

### 規範
* 場景與 Prefab 圖片資源預設使用 `en` 資料夾下的圖片 
* 所有語系都要符合該語系的對位

### 語系圖檔擺放規則
* 所有語系資源放置於 `Text` 資料夾下，可再開子資料夾分類  
* 請勿將資源直接散落在 `Img` 資料夾底下

 
### 賠付表命名
* **2025.06.20** 更新
* 命名格式：`PaytablePage_xx.jpg`
* 編號請用兩位數命名/避免超過10張時排序有問題

### 目錄架構
  ![](./resources/images/image_16.png)


## 16. 宣告規範

### AnnounceView.ts

獨立一個class
宣告要放置於天地BAR上方，後面背景需暫停，如需與背景或盤面配合演出除外（除外的請跟企劃確認）
宣告prefab請不要一開始就拉到場景上
場景可以先拉好位置節點
在需要第一次使用的時候再建立

### 說明

2024.11.05
ProclaimButton.ts 新增接口 （平台Git 已更新）
不需要自己建立開始收集按鈕及快轉按鈕，亦無需帶入自動玩參數
請詢問企劃 確認開始與收集按鈕是否合適

### 動畫事件處理

- **START**: 跑分4s(點擊跳過跳到動畫4s，若是自動玩等待N秒後自動點開始，N為平台設定)
- **LOOP**: LOOP開始時同時顯示Collect按鈕
- **END**: 點擊Collect按鈕同時播End
- **END(自動玩)**: Collect顯示5s後，自動點擊播End

**請參照寫法與命名 方便未來搜尋方便**

### 開始宣告範例
 ```ts
  public FgDeclare() {
    let sticker = GamesChief.SlotGame.ProclaimButton;
    let spine: sp.Skeleton;
    spine.setAnimation(0, "Start", false);
    spine.addAnimation(0, "Loop", true);
    spine.setCompleteListener((trackEntry: sp.spine.TrackEntry) => {
      if ( trackEntry.animation.name == "Start" ) {
        spine.setCompleteListener(null);
        // 顯示開始按鈕
        sticker.ShowStartButton();
        // 點擊開始按鈕的回調事件
        let endCb = () => {
          spine.setAnimation(0, "End", false);
          spine.setCompleteListener((trackEntry: sp.spine.TrackEntry) => {
            if ( trackEntry.animation.name == "End" ) {
              spine.setCompleteListener(null);
            }
          });
        };
        // 開始按鈕的位置與回調設定
        sticker.SetButtonTouchEvent(endCb, v3(0, -335));
      }
    });
  }
 ```

### 跑分宣告範例 （特色/JP結算）
```ts
  public FgCompliment() {
    let skipTime = 4;
    let sticker = GamesChief.SlotGame.ProclaimButton;
    let spine: sp.Skeleton;
    let track: sp.spine.TrackEntry = spine.setAnimation(0, "Start", false);
    spine.addAnimation(0, "Loop", true);
    spine.setCompleteListener((trackEntry: sp.spine.TrackEntry) => {
      if (trackEntry.animation.name == "Start") {
        // 顯示按鈕
        sticker.ShowCollectButton()
      }
    });

    let score: RollingNumberLabel;
    score.RollNumber(0, totalWin, true);

    // 點擊任一處回調設定事件
    let skipCb = () => {
      spine.setCompleteListener(null);
      // 立刻顯示按鈕
      sticker.ShowCollectButton(0);
      GamesChief.SlotGame.GameAudio.SetCurrentTime(soundId, skipTime);
      track.trackTime = skipTime;
      score.RollNumberTo(totalWin, false);
      spine.setCompleteListener((trackEntry: sp.spine.TrackEntry) => {
      log("[Game][FGCompliment][clickCB] name:", trackEntry.animation.name);
      if (trackEntry.animation.name == "Loop") {
        spine.setCompleteListener(null);
      }
      });
    };
    // 點擊任一處回調設定
    sticker.SetSkipTouchEvent(skipCb);

    // 點擊收集按鈕的回調事件
    let endCb = () => {
      spine.setAnimation(0, "End", false);
      spine.setCompleteListener(() => {
        spine.setCompleteListener(null);
      });
    };
    // 收集按鈕的位置與回調設定
    sticker.SetButtonTouchEvent(endCb, v3(0, -385));
  }
```

---

## 18. KMBT

### 規範
* 只要有數字的地方都要跟企劃確認是否要使用KMBT位數
**基本格式**
有縮寫情況：整數位最多顯示3位數+小數點後固定顯示三位數+英文縮寫

### 結算宣告面板

20250808
數字顯示規則
無縮寫情況：以可顯示不會破圖為止
有縮寫情況：整數位最多顯示3位數+小數點後固定顯示三位數+英文縮寫
可使用NumberUtils.FormatNumberKMNTv3處理
範例：12.345K、123.456K、1.234M

### JpPanel

1. 請使用JpRolling
2. 可以企劃確認，進度確認時請展示
   ![](./resources/images/image_19.png)

### V4 (JP面板)

2025.07.30
000.000單位
/// KMBT規則_JP面板 (須遵守規範)
0.基本格式
無縮寫情況：顯示完整數字，不顯示小數點後的位數
有縮寫情況：整數位最多顯示3位數+小數點後固定顯示三位數+英文縮寫

1. 有無跑分
   → 有：小數點取3位
   → 無：條件2
2. 小數點後的數字大於1
   → 有：小數點取3位
   → 無：條件3
3. 相同單位的其他數字
   → 有小數點3位：小數點3位
   → 無小數點3位：無

範例1：
GRAND 8,000,000
MAJOR 7,000,000
MINI 800,000
這時候顯示
GRAND 8M
MAJOR 7M
MINI 800K

範例2：
GRAND 9,500,000
MAJOR 7,000,000
MINI 800,000
這時候顯示
GRAND 9.500M
MAJOR 7.000M
MINI 800K

---

## 20. 開場動畫/前導動畫

* [參考影片（此版本沒有快動動畫按鈕）](https://drive.google.com/file/d/13_W5rdj6K3kYafLERIYQq42id7o1Ea2g/view?usp=drive_link)

### 規範
* 天BAR、地BAR、側邊欄不顯示(如果前導動畫透明時，也不該看到)
* 需要有快轉按鈕
* 同日上線，不播第二次
* 返回遊戲不會有開場動畫
* 動畫開始的時
  `GamesChief.SlotGame.BlockPlatformUI()`
* 動畫結束的時
  `GamesChief.SlotGame.UnblockPlatformUI()`
* 如開場動畫太複雜，無法套用公版模式，需自己製作請符合上述規範

### 共用元件
* 新增GameIntro.prefab
* 只支援簡單開場動畫，其他如需增加功能請提出～

### 範本

```ts
  /**
    * 顯示開場動畫
    * @param endFunc 動畫播畢的回調事件
    */
    public ShowGameIntro(endFunc: Function) {
      let isIntroShown:boolean = GameIntro.IsIntroShown();
      if( !isIntroShown ){
        let data: GameIntroData = new GameIntroData();
        data.spineComponent = spine 元件
        data.aniName =  spine 動畫名稱
        data.endFunc = endFunc;
        data.fastForwardTimeSec = 快轉到第幾秒
        // data.audioPath = 開場動畫的音效路徑
        data.eventFunc = (trackEntry: sp.spine.TrackEntry, event: sp.spine.Event) => {
          if( event.data.name == "Tran"){
            log("[][GameIntro][ShowGameIntro][Tran]");
          }
        }
        data.startFunc = 開始播放動畫回調
        let gameIntro: GameIntro = instantiate(this.m_gameIntroPrefab).getComponent(GameIntro);
        gameIntro.ShowGameIntro(data);
      }else{
        endFunc && endFunc();
      }
    }
```
   
```ts
  // 清除開場動畫紀錄
  GameIntro.ClearGameIntroData()

  // 測試後，請在程式碼中移除
  // 改用GodHand清除功能
```
### 歷史紀錄
* 以下參數已棄用 2025/02/11
  `/** @deprecated 已棄用 會自動判斷直橫版 */`
  `skipBtnPositionType: number;`
  `/** @deprecated 已棄用 播放幾秒後隱藏快轉按鈕，請使用fastForwardTimeSec  */`
  `hideSkipBtnTimeSec: number;`

---

## 27. Symbol

### 對應server編號
* 定義命名為直觀的名稱，並註解說明。
* 以Symbol_00為例，假設該Symbol代表的內容為"J" :
  ```ts
    enum SYMBOL {
      /** J */
      J = 10,
    }
  ```

### 假輪帶權重設定
* 如果後來symbol定義在製作過程中有調動symbol或增加Symbol，請通知企劃，並寫在反饋表上，並確認假輪帶權重表格是否需對應更動。
* 過往經驗：三壁寶馬新增Symbol，輪帶權重資料並未調整。

---

## 30. 輪帶層級

### 層級順序

* 輪帶轉動過程、盤面停輪都須遵守
* 動態層級 > 靜態層級
* 特殊符號層級 > 所有符號層級( 特殊符號例如: SCATTER、蒐集符號，依各遊戲有所不同，詳情詢問企劃)
* 請用慢速度觀察假輪帶再轉過程中，symbol層級是否正確，請務必測試。

  ![](./resources/images/image_21.png)

  ![](./resources/images/image_22.png)

---

## 37. 圖片壓縮紋理

### 說明
* 請檢查圖片壓縮紋理皆需設為false

### 作法一
* 直接調整 meta檔
  `"useCompressTexture": false,`

### 作法二
  ![](./resources/images/image_20.png)

---

## 38. 移除不必要資源

* 不確定的資源，請與企劃確認資源是否確定不使用，還是漏掉未處理。
* 移植遊戲的部分容易存在不必要資源
* 如何檢查：可針對檔案按右鍵 > 查找uuid使用
* 語系資源請針對en查找，在對應刪除tw/cn下的檔案(請確保en/tw/cn三個資料夾下的檔案數量與檔案名稱要一模一樣)


---
---
---

# 三、核心遊戲流程與邏輯

## 3. GameMain

### 檔案命名

* 遊戲主檔案命名為：`[遊戲名稱]Main.ts`

### 繼承

* 主檔案需繼承：
  ```ts
  GameMock.SlotGameBaseMock
  ```

### SlotGameOption 遊戲設定

* **GameVersion**：遊戲版本
  * 開發：0.02 (每次請 0.01跳號)。
  * 請回檔時，不管有沒有有更新腳本（只更新資源），版號都要更新版號。
  * 並對應回檔Git說明。
* **HighlightOffsetY**：側邊欄位置
  * 回傳圖片與企劃確認擺放是否合適，避免擋住 JP 或相關資訊
* **LiteWinOffset**：`TurboAwardView` 位置
  * 需置於盤面正中間，並回傳圖片與企劃確認
* **AudioLoadingProfile**：音樂音效路徑設定
* **AutoLoadLocaleText**：如有使用語系文字，請設為 `true`
* 其他功能請參考 `SlotGameOption.ts`
  ```ts
      /** [03-04-01] 回傳遊戲設定 */
      public GameOption(): SlotGameOption {
          const option: SlotGameOption = {
              GameVersion: CoinComboDefine.GAME_VERSION,
              GameCheckVersion: CoinComboDefine.GAME_CHECK_VERSION,
              AudioLoadingProfile: CoinComboDefine.AUDIO_FILE_PATH,
              AutoLoadLocaleText: true,
              LiteWinOffset: v3(0, -260),
              HighlightOffsetY: -150
          };
          return option;
      }
  ```

### Spin 按鈕事件

* 事件名稱：
  ```ts
      /** GameBar Spin 按鈕點擊事件 */
      public OnGameBarSpinButtonClicked(state: GameBarDefine.SpinButtonState) {
          switch (state) {
              case GameBarDefine.SpinButtonState.SPIN:
                  this.m_gameView.OnSpinBtnClick();
                  break;
              case GameBarDefine.SpinButtonState.STOP:
                  this.m_gameView.OnStopBtnClick();
                  break;
          }
      }
  ```

### 階段定義與流程[03]

* 階段：

  ```ts
  // 
  const MAIN_STATE = Enum({
      JOIN: 1,
      INIT_GAME: 2,
      RES_CHECK: 3,
      GAME: 4,
  });
  ```
* **JOIN**：確認平台是否 Ready
* **INIT_GAME**：發送遊戲初始封包
* **RES_CHECK**：確認音樂音效資源是否 Ready（`GamesChief.SlotGame.IsAudioAssetsReady`）
* **GAME**：遊戲準備就緒後通知平台（`GamesChief.SlotGame.GameReady()`）
* 流程：

  ```ts
  // 
  public update(dt: number) {
    super.update && super.update(dt);
    let currentState = this.m_state.Tick();
    switch (currentState) {
        case MAIN_STATE.JOIN: {
          if (GamesChief.SlotGame.IsPlatformReady && GamesChief.SlotGame.IsGameSessionReady && GamesChief.SlotGame.IsCommonGameInfoReady) {
              this.m_state.NextState(MAIN_STATE.INIT_GAME);
          }
          break;
        }
        case MAIN_STATE.INIT_GAME: {
          break;
        }
        case MAIN_STATE.RES_CHECK: {
          if (GamesChief.SlotGame.IsAudioAssetsReady) {
              this.m_state.NextState(MAIN_STATE.GAME);
          }
          break;
        }
        case MAIN_STATE.GAME: {
          break;
        }
    }
  }
  ```

### Bet資訊更新

* 處理：
  `CommonGameInfo` 資料
* 觸發時機：
  1. 等級提升
  2. 收到封包 `G2U_COMMON_COMMAND_BET_SETTING_ACK`：
    - 遊戲 `JoinGame` 之後
    - Reload 並且玩家 Spin 發生錯誤之後
* 範例：

  ```ts
    /** Bet資訊更新 */
    public OnBetInfoUpdate(): void {
      if (this.m_gameView.IsInit && this.m_gameView.IsBetChangeable()) {
          GamesChief.SlotGame.CheckAndUpdateBetList();
      }
    }
  ```

### 轉場動畫與遊戲啟動時機

* 遊戲就緒時通知平台
  ```ts
    GamesChief.SlotGame.GameReady()
  ```
* 於`OnTransitionHideEnded` 確認轉場畫面已隱藏後再啟動遊戲
  * `OnTransitionHide`（可能有機會還沒隱藏完畢）
  * 確認：返回遊戲或前導動畫時，確保表演不會被卡掉
  * 過往經驗：SC遊戲很常遇到LoadingView尚未隱藏結束時就開始遊戲表演，造成部分表演被看到
* 範例：
  ```ts
    /** 轉場畫面隱藏成功 */
    public OnTransitionHideEnded(): void {
        log("[Game][OnTransitionHideEnded]");
        this.m_gameView.GameStart();
    }
  ```
* 錯誤經驗紀錄：同時呼叫 `this.m_gameView.GameStart()` 與 `GameReady()` 可能導致未解 `loading` 卻已進入遊戲的情況
* 錯誤示範（升版遊戲遇到）

  ```ts
    GamesChief.SlotGame.GameReady()
    this.m_gameView.GameStart();
  ```

### 阻擋/解除 平台UI
* 用於開場動畫中阻擋天 Bar、地 Bar、側邊欄功能
* 使用公版開場/前導動畫可不處理
  ```ts
  GamesChief.SlotGame.BlockPlatformUI()
  GamesChief.SlotGame.UnblockPlatformUI()
  ```

### 其他

* **更新日期**：2025/08/13
* **可以詢問人員**：無特定人員
* **相關工具**：檔案命名檢查

---
---

## 8. SlotReel

### 檔案命名
* [遊戲名稱] + SlotReel.ts

### 繼承
* CommonSpinnerControl

### 初始盤面
* 請跟企劃確認顯示初始盤面：固定 or 不固定的未中獎盤面（[參考盤面25](#25-盤面)）

### 注意
* 如需要請拆分MainGame / FreeGame / BonusGame
* 以維護性方便為主

---

## 10. 跑分

### Turbo跑分(TurboAwardView)

* Turbo模式判斷
  * `GamesChief.Status.IsTurboMode`
* 設置贏分金額
  * `GamesChief.SlotGame.ShowLiteWin`
* 時機
  * MainGame且自動玩狀態下
  * 如有BigWin或觸發JP，也不走此方式
  * 特色遊戲不走此方式
* 規範
  * 取消停輪間隔時間
* 顯示位置設定
  * GameMain.ts > SlotGameOption  > LiteWinOffset
  * TurboAward位置請調整至盤面正中間，示意圖未正確擺放盤面中間
* 擺放位置錯誤示意圖

  ![](./resources/images/image_09.png)

* 流程示意圖（阿包提供）

  ![](./resources/images/image_10.png)

### 一般跑分

* JP是否要跳宣告，請問各企劃，(有些遊戲mini是不跳宣告，有些會)。

* 流程示意圖（阿包提供）

![](./resources/images/image_11.png)

### 新版跑分 & FrenzyWin(2025.06.13)

#### 規格&表演

[新版跑分示意影片](https://drive.google.com/file/d/1Wi-p3UxavxmT4mG1LoY7DBFSm5Tj0yar/view?usp=sharing)
1.規格照舊，但跑分方式不同

2.依照跑分倍率決定表演方式與強度，總共有十一種跑分(AwardType)，其中又以十倍以下或以上區分要跑一階段跑分或二階段跑分:
一階段跑分：地bar滾分
二階段跑分：地bar滾分+某個BigWin
(1) 0~1倍
(2) 1~2倍
(3) 2~5倍
(4) 5~7倍
(5) 7~10倍
=========我是十倍區隔線=========
(6) 10~20倍 (BigWin)
(7) 20~25倍 (MegaWin)
(8) 25~30倍 (HugeWin)
(9) 30~50倍 (SuperWin)
(10) 50~100倍 (UltimateWin)
(11) 100倍以上 (FrenzyWin)

3.承第2點，一階段跑分意指從0滾到最終值，而二階段跑分會由兩段跑分組成，第一段跑分會先從0滾到中間某個特定比例的值，
此時第一階段跑分會消失，開始播第二段跑分(某個BigWin)會再從此值滾到最終值
舉例：若現在贏分為1000，會先根據倍率決定要跑(1)~(11)哪一個設定，若此設定為一階段跑分，則跑分會從0滾到1000，
若為二階段跑分，則跑分會從0滾到1000*(某個比例，根據(6)~(11)有各別不同的比例)，假設比例為0.4，
第一段跑分會先從0滾到400，消失後再跑第二段跑分，會跳某個BigWin從400滾到1000

4.跳過功能:
一階段跑分：按一下會直接到最終值
二階段跑分：第一段跑分時按跳過，會接到第二段跑分．而第二段跑分按跳過時，會直接到最終值

#### 美術資源

各遊戲皆會有兩個prefab, FX_Coin_Btm.prefab(跑分用)與FrenzyWin.prefab(FrenzyWin用)，
兩個Prefab裡動畫皆有Start.Loop.End與Track_Hit，其中跑分用的Prefab裡動畫Skin有分LV1~LV3(效果強弱)，
各遊戲需自己判斷哪種AwardType要播哪一種Skin，且自行控制動畫與數字之間的開關
2025.07.16：
新增公版FX_Coin_Btm.prefab、FrenzyWin.prefab，放在路徑：assets/Framework/VegasSlots/Prefab/FrenzyWin

#### 使用方法

1.呼叫GamesChief.SlotGame.ShowWinEffectAndBigWin(endValue,winEffectCb,allEndCb)

2.其中winEffectCb為GameBarWinEffectDefineV2.WinEffectCallback()的class，需要由遊戲層帶入start.update.end三個function，
這三個Function剛好對應美術資源的Start.Loop.End動畫
各遊戲需自己判斷哪種AwardType需要播什麼動畫、什麼Skin，且自行控制動畫與數字之間的開關
![](./resources/images/image_12.png)

3.若有需要客製化跑分時間、音效等等的，可以參考GameBarWinEffectDefineV2.ts中的DefaultWinEffectSettingGroup，
用法跟之前一樣，需要使用GamesChief.SlotGame.GameBar.ApplyWinEffectSettingListV2()設定
但目前應該都是用預設的，如果是預設就不需要設定與呼叫

4.除了Turbo模式照舊，其餘有跑分的地方都要使用新版跑分，ex：特色遊戲結束後
註：特色遊戲結束後要先清空地Bar總分，再播新版跑分(確保都從0開始跑)

#### 使用範例

[範例程式碼](https://drive.google.com/file/d/1AMbErIK3yMAbs7-De3v9CeRq22T3TbP3/view?usp=sharing)

---

## 21. 結算宣告跑分流程

### 規範

<跑分表演順序>

1. 結算宣告(FG、BG、JP)
2. 地BAR跑分
3. 大獎動畫(BIGWIN…)

*地BAR跑分時間不建議調整長短(共用)，除特殊情況

---

## 23. Bet

### 推薦BET

* 推薦BET：從子大廳進入主場時使用(包含斷線重連)
* 範例情況
*一般進入主場：推薦BET
*免費遊戲中途斷線(有返回子大廳 / 閃退)：FG使用Server給的BET，回MG後使用推薦BET
*免費遊戲中途瞬斷(無返回子大廳 / 閃退)：BET不變
----------------------------------------------

2024.11.24 測試方法( 需更新平台git ):

1. 大廳->MG(顯示推薦BET)->自選一個BET->特色->MG(持續顯示自選的那個BET)
2. 大廳->MG(顯示推薦BET)->自選一個BET->特色->斷線->大廳->返回特色(顯示斷線當時的BET)->MG(顯示推薦BET)
   總結就是有進出大廳的動作，回到MG就要顯示推薦BET
   `this.m_gameBar.BetValue = GamesChief.SlotGame.GetSavedBet();`
   2025.05.29
   推薦BET規則調整
   1.解鎖最大JP的 BET
   2.上一次選定的BET
   兩者取大

---

## 24. 返回特色遊戲 (從大廳進入)

### 自動玩規格

如斷線前，有在FG SPIN過任意局數：自動玩
如斷線前，沒有在FG SPIN過：先跳特色遊戲宣告 → 自動玩狀態，但需手動點擊宣告才能開始

### Bet

有可能回遊戲時原bet已不存在，須以server給的bet顯示。使用setter會找最接近值，請使用ForceSetBetValue()強制設定押注值
`m_gameBar.ForceSetBetValue(bet)`
`ApplyReconnectGameInfo`

---

## 25. 盤面

### 規範

1.進入主場：預設未中獎固定盤面
2.SPIN失敗：預設未中獎固定盤面
3.斷線重連連回主場：斷線前盤面
預設未中獎固定盤面請企劃提供

---

## 26. JP

(No content provided for this section)

---

## 28. 轉盤

### 檔案命名
* [遊戲名]+[WheelControl]，範例：SamoyedWheelControl

### 繼承
* CommonWheelControl

---

## 29. 特色遊戲注意事項

### Bet檢查
* CheckAndUpdateBetList應只能在MainGame的Idle狀態執行
* 避免進特色的spin剛好升等且改變BetList，造成未知錯誤

### JP凍結
* 滾動的JP panel應暫停數值 Pause()
* 如果有得獎時滾動至目標值 Stop() 
* JP宣告後且拿完獎金後panel顯示的值要為bet*baseOdd(因為若是再獲得會是這個金額)。
* 離開特色後分為2種情況:
  1. 沒拿過的JP從暫停中恢復滾動。Run(false) //restart = false
  2. 拿過的JP重新跑動。Run(true) //restart = true
* 此項描述為預設規則，製作時請再與企劃確認，各遊戲可能會有差別化的表現方式。

### JP panel Touch / GameBar bet up

* 進入特色後bet不能增減，直到回MainGame
* GameBar: SetBetBtnEnable / SetBetBtnDisable

### 事件

* 在特色遊戲不能返回大廳
* 進入特色要發: ENTER_FREE_GAME / ENTER_BONUS_GAME / ENTER_FEATURE_GAME
* 離開特色要發: LEAVE_FREE_GAME / LEAVE_BONUS_GAME / LEAVE_FEATURE_GAME
* 該特色為free或是bonus請與企劃確認，FREE/BONUS事件正確發出後底層會處理左側功能按鈕及返回鍵（大廳返回鍵此呼叫點只是確保作用）

### 特色遊戲判斷(不判斷類型)

`GamesChief.Status.IsInFeature`

### 返回大廳按鈕

* 依各遊戲實際表演與企劃討論，切記不能提早鎖住暴雷
* 確定觸發 featureGame ， 上鎖所有功能(返回大廳等)
* 斷線返回遊戲在畫面一啟動時要鎖住
  `GamesChief.SlotGame.SetBackButtonEnabled(false);`

---

## 32. 金流

* 金流驗證：與企劃確認個階段結算時機

---

## 35. 短競賽(排行榜)

### 第一種模式：得分模式

#### Protocol欄位新增

在 Protocol-DataStruct 的 每一種SpinAck(可能有SpinAck、FgSpinAck、BgSpinAck、JpSpinAck，各遊戲作法不同) 中加入CommonSpinAck 欄位，
用於傳遞排行榜相關資訊：
![](./resources/images/image_23.png)

#### 傳送排行榜資料時機

各遊戲種類結束時，發送各自的CommonSpinAck
EX:
-MG表演結束後，發送MG的SpinAck的CommonSpinAck
-FG表演結束後，發送FG的SpinAck的CommonSpinAck
用法為：
`GamesChief.SlotGame.SubmitCommonSpinAck(SpinAck.common);`
詳細埋點請問各企劃

#### 注意事項

1.SubmitCommonSpinAck 方法需要在遊戲表演完全結束後呼叫。詳細埋點請問各企劃
2.在主遊戲(MG)和各種特色遊戲結束時都需要呼叫此方法。
3.若該遊戲能在特色遊戲中觸發另一個特色遊戲，若另一個特色遊戲結束後不會馬上更新財產，則只要等到特色遊戲全部結束後再呼叫
SubmitCommonSpinAck即可，(EX:FG裡面中BG，若BG結束後不會馬上更新財產，則等到FG結束後再發SubmitCommonSpinAck即可)
2025.07.11更新：
4.需在「該遊戲有開啟排行榜」以及「模式為得分模式」時，才要呼叫SubmitCommonSpinAck
請利用「GamesChief.SlotGame.IsTournamentEnabledForGame()」以及
「GamesChief.SlotGame.GetTournamentType() == RankingStruct.TournamentEventType.TOURNAMENT_EVENT_TYPE_WIN」
去做判斷

#### 如何測試

測試方法：等級35 贏分超過Bet 10 倍(這是觸發條件，但規則可能會隨時調整可詢問企劃)
![](./resources/images/image_24.png)

### 第二種模式：盤面模式

2025.07.08更新

#### 概述

在轉動過程中，掉落物會依附在盤面Symbol上轉動(但不顯示分數)，停輪時才顯示分數，盤面靜止後，所有的掉落物會先搜集在一起
，接著播原先第一種模式(得分模式)掉落物飛到側邊欄的動畫，完畢後再接續原先各遊戲的流程
[範例影片](https://drive.google.com/file/d/1vf4l-JvcYqnHIEAcjIBpjqF70z_X02Qb/view?usp=drive_link)

#### 規則與實作

前處理：
首先要先在輪帶symbol節點與symbol動畫節點上掛掉落物節點，透過呼叫GamesChief.SlotGame.CreateTournamentItem((itemNode)=>{})
即可創建與拿到一個掉落物節點

*註：
1.各遊戲自行決定要擺放的位置與大小，但位置通常是在Symbol右下角，請詢問企劃
2.掉落物節點是從Tournament_PointEarnItem.prefab實例出來的，節點內容可從這邊查詢

*個人做法：在Reel.ts的CreateSymbol()回傳的node底下以及我一開始在onload階段就會創建Symbol動畫節點池時的Symbol動畫節點上
掛掉落物節點
![](./resources/images/image_25.png)

輪帶轉動時:
在Reel.ts的OnSymbolEntering()去控制要不要顯示掉落物，如果是：
1.假轉資料：抽機率顯示掉落物開關，分數Label需隱藏
2.真實資料：需顯示掉落物節點以及分數Label，並設定分數(後續會說如何決定分數)

*註：
1.假轉資料顯示掉落物的機率，請詢問企劃，我目前是用30%
2.需在「該遊戲有開啟排行榜」以及「模式為盤面掉落」時，才要顯示symbol上的掉落物，其餘狀況需要關閉(請看橘框部分)
請利用「GamesChief.SlotGame.IsTournamentEnabledForGame()」以及
「GamesChief.SlotGame.GetTournamentType() == RankingStruct.TournamentEventType.TOURNAMENT_EVENT_TYPE_RAND_BY_PLATE」
去做判斷

*個人做法：我是用PlateformDropProperty結構去儲存，內容包含是否要顯示以及分數(isShow與point)
![](./resources/images/image_26.png)

設定分數及分配分數規則：
1.分數：由server給的，在CommonSpinAck的tournament.getPoint
2.分配分數規則：
(1) 盤面有N格，抽N * 0.75格來塞掉落物，取最小整數值
(2) 每格要塞的分數為1~ (剩餘總分/剩餘分配數量格) - 1
(3) 呼叫GamesChief.SlotGame.CalculateTournamentPoint(總格子數, 總分, 抽格子數的百分比、預設為75%)，
就會回傳相對應格子數長度的分數陣列
(4) 至於要把分數塞到哪一格，各遊戲自己寫
![](./resources/images/image_27.png)

停輪時的Symbol動畫節點：
1.在播放Symbol停輪動畫時，Symbol動畫節點上也要記得設定與打開掉落物分數
2.記得一樣要利用「該遊戲有開啟排行榜」以及「模式為盤面掉落」去做判斷，這邊就不做截圖了

停輪後掉落物搜集：
1.與得分模式一樣都是呼叫GamesChief.SlotGame.SubmitCommonSpinAck，只是要多帶入option(如圖)
2.開始搜集的callback，需要讓掉落物漸隱，這樣銜接看起來才不會奇怪，記得symbol靜態圖與動畫節點上的掉落物都要處理
3.搜集結束callback就是繼續接著原本遊戲流程
4.一樣要判斷「該遊戲有開啟排行榜」以及「模式為盤面掉落」時才演
![](./resources/images/image_28.png)
![](./resources/images/image_29.png)

#### 如何測試

1.請server開啟該遊戲排行榜以及設定為盤面模式
2.總之表演跟範例影片一樣即可
3.排行榜都會有限時，當排行榜結束時，請確保下一轉時盤面上掉落物是否正確出現及消失

>> 舉例：當前為盤面模式，或許結束後又會切回得分模式，那就要確保結束時的下一轉掛在Symbol上的掉落物不能出現
>> 又或許結束後排行榜為關閉狀態，那就要掉落物相關確保都不能出現，總之每個模式之間的切換都要測過
>>

只會在MainGame流程觸發

---

## 遊戲流程
### MainGame
* MainGame>中獎表演流程>BigWin檢查>財產結算給獎事件發送

### FeatureGame
* FeatureGame>結算宣告>按下按鈕>離開特色事件發送>BigWin檢查(新版跑分)>財產結算給獎事件發送

### 說明
* 因應平台機制[四寶箱]功能，詳加以上規範(特殊遊戲除外，並請提出與企劃討論 > 企劃在與耶穌確認)
* 按下特色結算宣告按鈕時，請直接發送離開特色遊戲事件（時機點錯誤會影響四寶箱觸發時間點）
* MainGame不管有沒有觸法BigWin都直接呼叫 & FeatureGame結算宣告按下按鈕後的CallBack 也直接呼叫
* 要改成新版跑分
 ```ts
  GamesChief.SlotGame.DeclareBigWin(betValue, totalWin, () => {
    // 更新金流
    Dispatcher.Shared.Dispatch(EventDefine.GAME.CURRENCY_UPDATE_BY_REWARD, totalWin);
  });
 ```
---

## 收集物品
* 蒐集物、主視覺人物需加入點擊事件後動畫表演。
* 當該蒐集物/人物處於idle狀態時，即可讓玩家點擊(不用區分MG/FG、SPIN/非SPIN狀態)
* 若點擊表演期間，有遊戲需要進行的表演，以遊戲為主
* 非每款遊戲都需要加
* 但企劃文件如未提，請"主動“跟企劃確認，如確認不需要處理，請企劃於文件上註明。

---

## 特色遊戲轉動次數
* FreeSpins(第幾轉)更新時機，調整成在按下SPIN時就更新。
* 獲得局數請與企劃確認有無加局動畫表演。
* 之前有專案製作遺漏，請協助注意。

---
---
---

# 四、網路封包與資料結構

## 17. GameProtocol

### 檔案命名
* `專案遊戲名稱`+ GameProtocol.ts
* 只放協定，封包結構請放置拆出GameStructure.ts

### 封包編號
* 每一次都需要與Server確認前端後端的編號是否有對應，並移除不需要的封包編號，避免製作新的遊戲，（直接複製前一版的程式碼而沒確認，殘留沒必要的編號）。
* 統一格式如下 GAME_INFO_REQ 不需要再加上遊戲名稱
* 請寫註解
  ```ts
  export enum TWIN_STARLINE_U2G_PROTOCOL {
      /** 遊戲資訊要求 */
      GAME_INFO_REQ = 1,
      /** Main Game 押注要求 */
      SPIN_REQ = 2,
      /** Free Game 押注要求 */
      FREE_SPIN_REQ = 3,
  }
  ```

### 其他
* **更新日期**：2025/08/13
* **可以詢問人員**：無特定人員
* **相關工具**：

---
---

## 17. GameStructure

### 注意
* 請務必要測試spinAck.ackType != ACK_TYPE.SUCCESS。
* 確認如遇到非正常階段時，流程處理都正確。
* 過往很常被忽略，通常在真的遇到，才發現後續流程處理不正確，（故在此特別提醒）。
* 測試方式請參考下方。

### 規範與注意
* enum定義請放在最上面
* 命名請全大寫，請參考CodeStyle
* 請註解說明
* 命名時，不需在內層又重複相同關鍵字
  ```ts
  `ACK_TYPE請全大寫，很常被忽略`
  export enum ACK_TYPE {
      `不需要加AT`
      /** 成功 */
      AT_SUCCESS = 0,
      /** 玩家金額不足 */
      AT_MONEY_NOT_ENOUGH = 1,
      `直接命名即可`
      /** bet 金額異常 */
      MONEY_ABNORMAL = 2,
      /** 不在MG狀態 */
      NOT_IN_MAIN = 3,
      /** 不在FG狀態 */
      NOT_IN_FREE = 4,
      MAX = 5,
  }
  ```

* 封包結構順序：請同類型的擺在一起(REQ寄送用封包/ACK收到回應的封包)，擺放順序盡量COMMON > ACK > REQ (非強制)
* 封包結構如有對應型別變數請直接使用，不要直接填number
  ```ts
  @CarriarDecorator.ClassName("BlockInfo")
  export class BlockInfo extends CarriarParser.AliasDefine {
      /** 區塊索引 */
      bgType: BG_AREA_TYPE = BG_AREA_TYPE.NONE;
      /** 區塊位置(左上角) */
      pos: Pos = null;
      /** 區塊的獎勵值(包含JP) */
      win: BigNumber = new BigNumber(0);
      /** 區塊的乘倍值 */
      multiplier: number = 0;
      /** 開始區塊的JP類型 */
      startJpType: JP_TYPE = JP_TYPE.MAX;
      /** 結束區塊的JP類型(轉到未解鎖的JP會降階) */
      endJpType: JP_TYPE = JP_TYPE.MAX;

      constructor() {
              super(["bgType", "n"],
                      ["pos", "p", Pos],
                      ["win", "w", BigNumber],
                      ["multiplier", "m"],
                      ["startJpType", "st"],
                      ["endJpType", "et"]);
      }
  }
  ```



### SpinReq
* 封包結構
  ```ts
  @CarriarDecorator.ClassName("SpinReq")
  export class SpinReq extends CarriarParser.AliasDefine {
      /** 押住金額 */
      bet: number = 0
      /** 作弊碼 */
      cheatCode: number = 0
      /** 時間戳 */
      betUnlockTS: number = 0;
      constructor() {
          super(
              ["bet", "b"],
              ["cheatCode", "c"],
              ["betUnlockTS", "buts"],
          )
      }
  }
  ```

* 寄送封包
  ```ts
  let spinReq: SpinReq = new SpinReq();
  spinReq.bet = this.m_gameBar.BetValue;
  spinReq.cheatType = this.m_gameBar.CheatType;
  spinReq.betUnlockTS = GamesChief.SlotGame.GetCommonGameInfo().BetUnlockTS;
  GamesChief.SlotGame.SessionQuery(Protocol.U2G.SPIN_REQ, spinReq)
  ```

### SpinAck
* 封包結構
  ```ts
  @CarriarDecorator.ClassName("SpinAck")
  export class SpinAck extends CarriarParser.AliasDefine {
      ackType: ACK_TYPE = 0;
      /** 目前jp抽水的金額 */
      jpInfo: BigNumber[] = [];
      /** 所有盤面要傳的東西都放在這裡(包含但不限於累積進度條, 剩餘轉數) */
      plateData: PlateData = null;
      /** 共用層  */
      common: GameCommonCommand.CommonSpinAck = null;
      constructor() {
              super(
                      ["ackType", "at"],
                      ["jpInfo", "ji", JpInfo],
                      ["plateData", "pd", PlateData],
                      ["common", "c", GameCommonCommand.CommonSpinAck]
              );
      }
  }
  ```

* 收到封包：需針對正常/錯誤流程處理
    ```ts
    if (spinAck.ackType != ACK_TYPE.SUCCESS) {
        GamesChief.SlotGame.GameBar.StopAutoPlay();
        Dispatcher.Shared.Dispatch(EventDefine.GAME.CURRENCY_REVERT_BY_BET, this.m_gameBar.BetValue);
        Dispatcher.Shared.Dispatch(EventDefine.GAME.SPIN_INVALID);
    }
    ```

* 盤面應停在**預設無得獎盤面** 可與企劃確認(盡量統一使用遊戲一開始進來的預設盤面)
* ackType 有對應型別變數，在宣告時請直接帶ACK_TYPE而不是填number
* 測試流程：
  * 測試方式1，在收到封包後強制設定：        
    ```ts
    spinAck.ackType = GameCommonCommand.SPIN_ACK_TYPE.TIME_STAMP_INVALID
    ```

  * 測試方式2，傳送不同的時間戳記或不存在的 Bet：

    ```ts
    let req = new SpinReq();
    req.bet = this.m_bet
    req.cheatType = GamesChief.SlotGame.GameBar.CheatType;
    req.betUnlockTS = // 傳送不同的戳記
    GamesChief.SlotGame.SessionQuery(MODERN_RICHES_U2G_PROTOCOL.SPIN_REQ, req);
    ```





### CommonGameInfo

* 取得方式
  ```ts
  GamesChief.SlotGame.GetCommonGameInfo()
  ```

* 結構
  ```ts
  /**
   * 遊戲共用的押注設定
   */
  @CarriarDecorator.ClassName("CommonBetInfo")
  export class CommonGameInfo extends CarriarParser.AliasDefine {
    BetList: BetInfo[] = [];
    JpList: JpSetting[] = [];
    UnlockList: UnLockInfo[] = [];
    BetUnlockTS: number = 0;
    constructor() {
        super(
            ["BetList", "bl", BetInfo],
            ["JpList", "jl", JpSetting],
            ["UnlockList", "ul", UnLockInfo],
            ["BetUnlockTS", "bt"]
        );
    }
    Clone(): CommonGameInfo {
        let clone = new CommonGameInfo();
        clone.BetList = this.BetList.map((info) => {
            return info.Clone();
        });
        clone.JpList = this.JpList.map((info) => {
            return info.Clone();
        });
        clone.UnlockList = this.UnlockList.map((info) => {
            return info.Clone();
        });
        clone.BetUnlockTS = this.BetUnlockTS;
        return clone;
    }
  }
  ```

* BetList 押注列表
  * `GameBar` 的 BetList
  * 透過以下方式設定：
    ```ts
    GamesChief.SlotGame.CheckAndUpdateBetList()
    ```
    ![](./resources/images/image_07.png)

* JpList （JP 基本賠率列表）
  * JP 金額計算公式：`JP 金額 = BaseOdds * bet + 抽水`
  * 遊戲 `GameInfo` 會給抽水資料
  * 每一轉都要更新抽水資料
  ```ts
  /** JP類型 */
  Type: number = 0;
  /** 押注的倍數 */
  BaseOdds: number = 0;
  ```

* UnlockList（解鎖列表 / BetUnlockTS 時間戳記）
  * 會因玩家等級或 Bet 而鎖住
  * 運用於 JP，可能包含其他機制的解鎖條件（例如收集 Bar）
  * 只有有上鎖條件的項目會傳值
  ```ts
  /** 對應 UNLOCK_TYPE 請與 Server 確認 */
  UnlockType: number = 0;
  /** 要解鎖這個 TYPE 最低需要的押注量 */
  Bet: number = 0;
  /** 要解鎖這個 TYPE 最低需要的等級 */
  UnlockLevel: number = 0;
  ```

* BetUnlockTS 時間戳記
 * 寄送SpinReq時需傳送

* 事件監聽
  ```ts
  EventDefine.GAME.BET_UP_STATUS_CHANGED
  ```
  * 觸發時機：
    * 切換 Bet 後
    * 升級
    * 吃到重讀設定

* 狀態判斷注意事項
  > [！請特別注意！] Server 只會給有設定的資料，未給資料的項目都應判斷為「未鎖住」
  * 場景上的等級鎖、BET 鎖物件預設都應該隱藏
  * 兩個常見問題（都在結案後才被發現）：
    1. 沒有資料項目，又沒有走到判斷流程 → 該項目被鎖住（例如圖片：預設拉到場景，active 未關閉，因沒有該項目所以沒走流程）
    2. 一開始營運操作設定有資料，後來規格調整 Server 不再傳資料 → 要確保該項目不被鎖住

* 測試方法
  * **2025.06.02**
  * 請 Server 不要傳任何資料
  * Client 一進遊戲收到 `201` 封包直接清空相關 UnlockList 進行測試
  
* JP 及收集 Bar 規範
  * 等級鎖、Bet鎖(功能相當，請合併使用)
  * Bet鎖需要能夠點擊解鎖
  * 進入遊戲時 JP 及收集 Bar 不表演解鎖與刷光效果
  * ![](./resources/images/image_08.png)




---

### GameInfoAck

* JP處理
  * 兩種情況：一般正常進到遊戲時、返回遊戲(斷線重連)回到特色遊戲時。
    * 返回遊戲(斷線重連)回到特色遊戲時，JP設定請從GameInfoAck取得，還原斷線當下該局的JP資料，故僅重新連回特色遊戲時以下兩者才有值，
    * 一般正常進到遊戲時，請從CommonGameInfo取得JP資訊。
  * 詳情可見"串接VF"頁籤-斷線重連。

* 解鎖資訊
  * `unlockInfoList: GameCommonCommand.UnLockInfo[] = [];`

* JP 設定
  * `jpSettingVec: GameCommonCommand.JpSetting[] = [];`

### 其他
* **更新日期**：2025/08/13
* **可以詢問人員**：無特定人員
* **相關工具**：

---
---
---

# 五、開發與測試

## 13. Debug
* 請注意任何協助開發及測試用的功能與腳本（DebugPanel或作弊碼），務必確保正式版是不會開啟的狀態，且預設是關閉狀態。
* 場景或Prefab的 active = false
* 請使用 DEBUG && EnvConfig.IS_DEV && !EnvConfig.IS_HAPPY
* 回檔前請調整參數測試，再度確保在正式版本不會顯示
* 實際遇到案例：協助升級的海龍之星 > 雖有使用 EnvConfig.IS_DEV 來控制 active 開啟，但預設沒有關閉，所以正式版本還是看得到DebugPanel
---

## 22. 作弊碼

### 注意
* 請特別加入判斷，只在開發模式才會生效
* `DEBUG && EnvConfig.IS_DEV && !EnvConfig.IS_HAPPY`


### Client
* 1~500：Client測試用，可以輸入作弊碼進行特殊功能測試。
* 請與Server確認是否有避開，特殊情況請提出～

### Server
- **1000**：請Sever 回傳前一局資料
- **999**：清除斷線資料


---

## 33. GodHand

### 開啟位置

* 設定 > GodHand > 左邊畫面會多一顆箭頭按鈕

### 遊戲共用項目
* 清除開場動畫/前導動畫的紀錄
* 隱藏/顯示 作弊碼
* 隱藏/顯示 性能統計資訊 （FPS／DrawCall）
* 隱藏/顯示 平台Debug資訊 (財產)

### 輪帶速度
* 只需帶入遊戲輪帶速度設定，並設定監聽，取得測試輪帶進行測試
* NORMAL_SPIN_SETTING（目前無此功能）
* FASTER_SPIN_SETTING（正常模式） 
* TURBO_SPIN_SETTING（自動玩）


### 遊戲自定義金手指頁面
* 複製公版 VegasSlots/Prefab/GodHand
* 直版寬度 640(GodHandPage_P.prefab)
* 橫版寬度 900（ GodHandPage.prefab ）
* 請放置各遊戲下Common/Prefab/GodHand

### 遊戲階段事件監聽
* 2025.01.06 新增
* 遊戲事件發送監聽，用來判斷事件發送時機是否正確（發送請參考編號31遊戲事件）
* 請確認事件發送時機是否都正確

### 範例寫法

 ```ts
  @property({ type: Prefab, tooltip: "金手指主要面板" })
  private m_godHandPrefab: Prefab = null;

  /** 遊戲自定義的Prefab */
  @property({ type: [Prefab], tooltip: "金手指內容的Prefab" })
  private m_godHandContentPrefab: Prefab[] = [];
  ```

 ```ts
  /** 金手指 */
  private m_godHand: GodHandView = null;
  ```

 ```ts
  protected onDestroy(): void {
    if ( this.IsDebugMode() ) {
      if (this.m_godHand && this.m_godHand.node){
        this.m_godHand.node.destroy()
      }
    }
  }

  protected onDisable(): void {
    if ( this.IsDebugMode() ) {
      Dispatcher.Shared.Off(EventDefine.GAME.SHOW_GAME_HAND, this.ShowGodHand, this);
      Dispatcher.Shared.Off(GOD_HAND.REEL_UPDATE, this.OnReelUpdate, this);
    }
  }

  protected onEnable(): void {
    if (this.IsDebugMode() ) {
      Dispatcher.Shared.On(EventDefine.GAME.SHOW_GAME_HAND, this.ShowGodHand, this);
      Dispatcher.Shared.On(GOD_HAND.REEL_UPDATE, this.OnReelUpdate, this);
    }
  }
  ```

  ```ts
  //#region 金手指 相關 ======================================================================
  private m_spinSetting: CommonSpinnerSpeedConfig = null;

  public get GetDevSpinSetting(): CommonSpinnerSpeedConfig {
    return this.m_spinSetting;
  }

  private OnReelUpdate(reelData: CommonSpinnerSpeedConfig = null) {
    this.m_spinSetting = reelData;
  }

  /**
   * 判斷是否啟用Debug模式
   * @returns
   */
  private IsDebugMode() {
      return DEBUG && EnvConfig.IS_DEV && !EnvConfig.IS_HAPPY;
  }

    public CreateGodHand(){
    if ( this.IsDebugMode() ) {
      if (this.m_godHand == null) {
        this.m_godHand = instantiate(this.m_godHandPrefab).getComponent(GodHandView);
        let reelList: CommonSpinnerSpeedConfig[] = [];
        reelList["NORMAL_SPIN_SETTING"] = NORMAL_SPIN_SETTING;
        reelList["FASTER_SPIN_SETTING"] = FASTER_SPIN_SETTING;
        reelList["TURBO_SPIN_SETTING"] = TURBO_SPIN_SETTING;
        GamesChief.SlotGame.GameExteriorLayer.addChild(this.m_godHand.node);
        this.m_godHand.CreatePages(this.m_godHandContentPrefab, reelList);
      }
     }
  }

  public ShowGodHand() {
    if ( this.m_godHand ){
      this.m_godHand.node.active = true;
    }
  }
  //#endregion ======================================================================
  ```

---

## 34. 效能

### FPS
* 請隨時注意效能，應維持60
* 金手指可以隱藏/顯示 性能統計資訊 （FPS／DrawCall）

---
---
---

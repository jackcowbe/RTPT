# RTPT 開發日誌 (Devlog)

---

## 2026-12-01｜第一幀跑起來了，但我其實不知道自己在寫什麼（DrawFrame 與同步的撞牆期）

- **對應 Commit**：`fa58664`（`Drawframe`）
- **相關檔案**：`src/renderer.cpp`（`Renderer::DrawFrame`）

### 1. 這次的目標
接續前面切換到 `vk-bootstrap`（`e1a5668`）之後，把第一幀的 `DrawFrame()` 流程實作出來，完成最基本的「取得 Swapchain Image → Clear Color → Present」。

### 2. 卡關與真實心態
老實說，這段程式碼我沒有讓 AI 直接幫我生成，是自己一行一行打上去並成功執行的。
但執行成功的那一刻，我卻有一種強烈的無力感：**我仍然不知道自己在做什麼。**

我試著去翻官方 API 文件，也讀了 Vulkan 同步相關的資料，但還是無法把整段 `DrawFrame()` 的脈絡串起來：
- 為什麼這裡一定要放一個 `VkSemaphore`？
- 為什麼這裡要用 `VkImageMemoryBarrier2`？
- 這些同步物件跟參數到底哪些是「非這樣寫不可」，哪些其實「可以修改」？

這不是我第一次想放棄，整個過程非常難受。雖然後來花了好幾個小時終於摸清楚它的核心概念，我也覺得大方向至少是對的，但對自己的學習效率非常不滿意——我不認為理解這些應該要花這麼多時間。

---

## 2026-12-02｜修掉同步問題，但被 AI 幻覺搞到超躁（Per-Image Semaphore 與未竟的離屏構想）

- **對應 Commit**：`878866d`（`Use a render semaphore per swapchain image`）
- **相關檔案**：`src/renderer.h`、`src/renderer.cpp`

### 1. 原本想做的事 vs 實際落地
我原本的構想其實是想**建立一組不在 Swapchain 上的獨立 Image**，讓 CPU 可以動態挑選要寫入的目標影像。
但過程中跟 GPT 溝通完全不在同一個頻道上——它在生命週期與資源依賴上出現幻覺，一直不配合我原本的想法，害我浪費了很多時間。雖然最後兩邊想的東西不同，但確實都能解決「同步衝突」這個問題，只是因為這樣這次還沒把離屏 Image 做出來。

### 2. 這次實際修改的內容
最後先把焦點拉回解決原本 `DrawFrame()` 的同步問題：
- **每張 Swapchain Image 各自擁有獨立的 `VkSemaphore`**：在 `src/renderer.h` 新增了 `SwapchainImageData` 結構（成員包含 `VkImage image` 與 `VkSemaphore m_RenderSemaphore`），並用 `std::vector<SwapchainImageData> m_SwapchainImages` 封裝起來，避免不同張圖在 Present 還沒完成時共用同一個 semaphore。
- **補齊 Barrier 依賴鏈**：將 `toClearBarrier.srcStageMask` 從 `VK_PIPELINE_STAGE_2_NONE` 改為 `VK_PIPELINE_STAGE_2_CLEAR_BIT`，把 `vkAcquireNextImageKHR` 的 semaphore wait 跟 layout transition 接起來。

### 3. 心態紀錄
修改程式碼的過程超級煩，加上被 AI 的生命週期幻覺干擾，這次改完真的非常躁。不過至少把原本錯誤的同步寫法先修正到位了，至於「自己管理離屏 Image」的想法，就留到下一次直接動手做。

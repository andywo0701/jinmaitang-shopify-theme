# 金脈棠 Shopify Hosted Theme

此 ZIP 是 Shopify Hosted 網站的唯一前台版本，並不需要 Storefront API、Token、Buy Button 或外部 React 網站。

## 上傳與發布

在 Shopify Admin 前往 **Online Store → Themes → Add theme → Upload zip file**，上傳本 ZIP。上傳後先按 **Preview**，確認無誤才按 **Publish**。

## 必須建立的三個 Pages

Shopify Theme 不會代替商店建立 Page 資源。請到 **Online Store → Pages → Add page** 建立以下三個空白頁，並在右側 **Theme template** 指派指定模板：

| 頁面標題 | URL handle | Theme template |
|---|---|---|
| 食法指南 | `guide` | `page.guide` |
| 醫學實證 | `evidence` | `page.evidence` |
| 關於我們 | `about` | `page.about` |

建立後到 **Online Store → Navigation**，將導航連結分別指向三個 Page。

## 商品、購物車與結帳

在 **Products** 建立或啟用產品，設為 **Active** 並發布至 **Online Store**。Theme 會自動使用 Shopify 原生產品頁、購物車與 Checkout。最後到 **Settings → Domains** 將 `goldenvitalityhk.com` 設為 Primary domain。

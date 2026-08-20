# HTML 报告样式规范（Steep 编辑风）

> 来源：Steep — Style Reference（serif analytics on warm paper）
> 应用于 `<姓名>-<公司>-<岗位>-求职方案.html` 的全部样式。
> 核心气质：编辑感杂志版面——衬线大标题、暖白画布、97% 无彩色、单一桃色强调（每页至多一次）、大圆角卡片、胶囊按钮、极淡阴影。

## 设计 Token

| Token | 值 | 用途 |
|-------|-----|------|
| Ink Black | `#17191c` | 正文/标题/填充按钮，系统内唯一深色 |
| Paper White | `#ffffff` | 页面画布、浮动卡片 |
| Mist Gray | `#f2f2f3` | 中性卡片底 |
| Fog White | `#fafafb` | 交替区块底 |
| Slate Gray | `#777b86` | 辅助说明文字 |
| Ash Gray | `#979799` | 幽灵标签文字 |
| Smoke Gray | `#a3a6af` | 占位/禁用文字 |
| Blush Peach | `#fbe1d1` | 强调卡（每页 1 次） |
| Sienna Brown | `#5d2a1a` | 桃色卡上的文字/描边 |
| Hairline | `#ececec` | 表格/输入框细边框 |
| Canvas Fog | `#f4f3f1` → `#fafafb` | 页面背景：暖纸感垂直渐变，替代纯白画布 |

- 标题字体：Georgia / 'Songti SC' / serif，**weight 400**，44px（报告主标题）26px（区块标题），字距 -0.5px
- 正文字体：系统无衬线 17px，行高 1.35；辅助文字 14-15px `#777b86`
- 圆角：卡片 24px / 浮动卡 20px / 输入 16px / 按钮 9999px
- 阴影（仅浮动卡用）：`0 0 0 1px rgba(4,23,43,.05), 0 20px 25px -5px rgba(0,0,0,.1), 0 8px 10px -6px rgba(0,0,0,.1)`
- 间距基单位 4px；区块间距 48-80px；卡片内边距 20-40px
- **背景**：body 使用暖纸感渐变 `linear-gradient(180deg,#f4f3f1,#fafafb)`，并叠加一处极淡桃色光晕 `radial-gradient(900px 360px at 85% -5%,rgba(251,225,209,.55),transparent 60%)`（warm-paper 质感，保持克制）
- **动效**：卡片 hover 轻浮起 + 极淡阴影，统一 `transition: transform .25s ease, box-shadow .25s ease, background .2s ease`；尊重 `prefers-reduced-motion`

## 禁用清单（Don'ts）

- ❌ 不使用彩色（蓝/绿/紫/红）徽章——仅黑白灰 + 桃/棕一对
- ❌ 标题不用粗体（≥600）——serif 保持 400 是签名特征
- ❌ 中性卡/桃色卡不加投影——只有浮动卡才有阴影
- ❌ 卡片圆角 < 16px、按钮 < 9999px
- ❌ 正文链接默认不画下划线——hover 才显示
- ❌ 桃色卡不放非白背景上
- ❌ Sienna 棕只用于桃色面，不用在白底正文

## CSS 模板

```css
:root {
  --ink:#17191c; --paper:#ffffff; --mist:#f2f2f3; --fog:#fafafb;
  --slate:#777b86; --ash:#979799; --smoke:#a3a6af;
  --peach:#fbe1d1; --sienna:#5d2a1a; --hairline:#ececec;
  --serif:Georgia,'Songti SC','Noto Serif SC','Times New Roman',serif;
  --sans:-apple-system,BlinkMacSystemFont,'Segoe UI','PingFang SC','Microsoft YaHei',sans-serif;
  --shadow-float:0 0 0 1px rgba(4,23,43,.05),0 20px 25px -5px rgba(0,0,0,.1),0 8px 10px -6px rgba(0,0,0,.1);
  --shadow-lift:0 0 0 1px rgba(4,23,43,.06),0 26px 40px -8px rgba(0,0,0,.14),0 10px 14px -8px rgba(0,0,0,.12);
  --bg-page:linear-gradient(180deg,#f4f3f1 0%,#fafafb 100%);
  --bg-glow:radial-gradient(900px 360px at 85% -5%,rgba(251,225,209,.55),transparent 60%);
}
*{box-sizing:border-box}
body{font-family:var(--sans);font-size:17px;line-height:1.35;color:var(--ink);
  background:var(--bg-page),var(--paper);margin:0;padding:0;
  background-attachment:fixed;min-height:100vh;}
.wrap{max-width:1200px;margin:0 auto;padding:64px 32px;position:relative;z-index:0;}
/* 桃色光晕层：固定在右上，不挡内容 */
.wrap::before{content:'';position:fixed;inset:0;background:var(--bg-glow);pointer-events:none;z-index:-1;}
/* 区块交替背景 */
.sec{padding:48px 0;}
.sec-fog{background:rgba(242,242,243,.6);border-radius:24px;padding:40px 28px;}
/* 标题：serif 400 */
h1{font-family:var(--serif);font-weight:400;font-size:44px;line-height:1.3;letter-spacing:-.66px;margin:0 0 12px;}
h2{font-family:var(--serif);font-weight:400;font-size:26px;line-height:1.3;letter-spacing:-.23px;margin:32px 0 12px;}
h3{font-family:var(--sans);font-weight:500;font-size:20px;margin:24px 0 8px;}
.sub{color:var(--slate);font-size:15px;margin-bottom:8px;}
.meta{color:var(--slate);font-size:15px;margin-bottom:32px;}
/* 中性卡片：hover 轻浮起 */
.card{background:var(--mist);border-radius:24px;padding:32px 24px;margin:20px 0;
  transition:transform .25s ease,box-shadow .25s ease,background .2s ease;}
.card:hover{transform:translateY(-4px);box-shadow:0 16px 24px -14px rgba(23,25,28,.18);}
/* 浮动卡片（评分/摘要等关键物）：hover 阴影加深 */
.float{background:var(--paper);border-radius:20px;box-shadow:var(--shadow-float);padding:20px;margin:20px 0;
  transition:transform .25s ease,box-shadow .25s ease;}
.float:hover{transform:translateY(-3px);box-shadow:var(--shadow-lift);}
/* 桃色强调卡：整页至多 1 次 */
.peach{background:var(--peach);color:var(--sienna);border-radius:24px;padding:32px;margin:24px 0;
  transition:transform .25s ease,box-shadow .25s ease;}
.peach:hover{transform:translateY(-3px);box-shadow:0 14px 26px -14px rgba(93,42,26,.28);}
.peach h2,.peach strong{color:var(--sienna);}
.peach h2{margin-top:0;}
/* 幽灵标签（替代彩色徽章） */
.tag{color:var(--ash);font-size:14px;font-weight:400;}
/* 幽灵胶囊标签（需强调时） */
.pill{display:inline-block;border:1px solid var(--ink);border-radius:9999px;padding:3px 16px;font-size:14px;color:var(--ink);margin:2px 4px 2px 0;
  transition:background .2s ease,color .2s ease;}
.pill:hover{background:var(--mist);}
/* 填充胶囊按钮（下载等主操作） */
.btn{display:inline-block;background:var(--ink);color:#fff;border-radius:9999px;padding:10px 24px;text-decoration:none;font-size:15px;border:1px solid var(--ink);
  transition:transform .2s ease,background .2s ease,box-shadow .2s ease;}
.btn:hover{transform:translateY(-2px);box-shadow:0 10px 20px -10px rgba(23,25,28,.4);text-decoration:none;}
.btn-ghost{background:transparent;color:var(--ink);border:1px solid var(--ink);}
.btn-ghost:hover{background:var(--mist);}
/* 表格 */
table{width:100%;border-collapse:collapse;margin:16px 0;font-size:15px;}
th,td{border:1px solid var(--hairline);padding:10px 12px;text-align:left;vertical-align:top;}
th{background:var(--mist);font-weight:500;color:var(--ink);}
tr{transition:background .2s ease;}
tbody tr:hover{background:#f7f7f8;}
/* 大分数 */
.score{font-family:var(--serif);font-weight:400;font-size:64px;line-height:1;letter-spacing:-.96px;color:var(--ink);}
/* 列表与引用 */
ul{padding-left:20px;margin:8px 0;} li{margin-bottom:6px;}
blockquote,.quote{border:none;background:var(--mist);border-radius:16px;padding:16px 20px;margin:12px 0;color:var(--ink);
  transition:background .2s ease;}
.quote:hover{background:#eaeaea;}
a{color:var(--ink);text-decoration:none;transition:color .2s ease;}
a:hover{text-decoration:underline;color:var(--slate);}
.foot{color:var(--slate);font-size:13px;text-align:center;padding:48px 0 24px;}
/* 简历区 */
.resume{border-top:1px solid var(--hairline);margin-top:24px;padding-top:24px;}
.resume h2{font-family:var(--serif);font-weight:400;font-size:26px;}
.resume strong{color:var(--ink);}
/* 动效降级：用户系统关闭动效时 */
@media (prefers-reduced-motion:reduce){
  .card,.float,.peach,.btn,.pill,.quote,.tr,tr{transition:none!important;transform:none!important;}
}
```

## 用法

1. 报告主标题：serif 44px；区块标题 h2：serif 26px
2. 每份报告**至多一张桃色卡**——放在「核心结论」处作为编辑强调
3. 评分、门槛表等关键数据用白色浮动卡（唯一允许阴影的元素）
4. 匹配度结论用幽灵胶囊标签（pill）而非彩色徽章
5. 下载按钮：filled pill；如配 ghost pill 成对出现

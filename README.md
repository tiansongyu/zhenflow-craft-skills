# ZhenFlow Craft Skills

一套从跨端私人影院项目（Web + Mobile Touch + 车机模式 + Nintendo Switch 原生 C++ + Android TV + Rust/Axum/PostgreSQL 18 + Caddy + Cloudflare）实战中沉淀出来的 **Agent Skills 工程技巧合集**。

遵循标准 Agent Skills（Antigravity / Claude Code / Codex / `npx skills`）的 **Progressive Disclosure（渐进式披露）** 规范：主 `SKILL.md` 保持精炼原则与决策清单，详细代码模式与排查手册按需沉入 `references/` 目录。

---

## 包含的 4 大 Skill 模块

| Skill | 适用场景 | 核心精华 |
| --- | --- | --- |
| [**`cinema-ui-craft`**](./skills/cinema-ui-craft/SKILL.md) | 影院级暗色 UI、触屏/鼠标双模视频控件、车机、手柄/遥控器大屏动效 | OLED 暗色设计令牌、屏蔽移动端合成 `mousemove` 的双模控件状态机、0ms 带元数据过渡与 SWR 快照、Magic Morph 流体聚焦白环、液态胶囊顶栏 + 120ms 防抖、静默焦点占位防抢焦、横向居中滚动公式、主题高对比防白底遮字 |
| [**`rust-edge-backend-craft`**](./skills/rust-edge-backend-craft/SKILL.md) | 低配 VPS（如 2C/1.6G）高并发 Rust 后端、PG18、Caddy 与 Cloudflare 调优 | 公共/私有分离缓存（匿名 0 SQL，源站 2–3ms）、Moka 字节权重 + Single-Flight 图床防击穿、`AtomicBool` 消除隐形全表扫描、持久化 `zf_device_id` Cookie 同设备会话去重、60s 鉴权缓存 + 节流实时在线统计、纯 Rust HMAC/ACS3 签名与 5 层防刷熔断、去 Axum+Caddy 双重压缩、Cloudflare Cache Rule 解锁图床边缘缓存、Linux TCP BBR + `fq` |
| [**`media-streaming-resilience`**](./skills/media-streaming-resilience/SKILL.md) | 跨端视频播放容灾、HLS 广告剥离、Switch / Android TV 原生播放与防崩溃 | 3.5s 有声黑屏检测 + 15s 缓冲停滞三级自愈、带安全阈值的 HLS 广告切片剥离、字幕手动关闭与自动续播不变量、Borealis `deletionPool` 迭代器失效/UAF 根治、Deko3D 三缓冲与外部 `libmpv` 同步、`QuarkRangeStream` 2MiB 双缓冲 Range 流、跨季 EOF 自动连播、Android TV Media3 + FFmpeg 全格式音频软解 |
| [**`engineering-debug-and-verification`**](./skills/engineering-debug-and-verification/SKILL.md) | 线上故障与性能排查、防回归静态/属性测试、零事故灰度发布与 OTA | TypeScript 编译器 AST 全库检查 React Rules of Hooks、毫秒级 C++/TS/Rust 纯函数属性与并发压测（500 轮重入压测）、源站 vs 公网边缘延迟拆解、`cf-cache-status` 与 PG `seq_scan` 定位、submodule 幂等补丁、`rsync --exclude` 护栏、Ed25519 签名静默 OTA |

---

## 目录结构

```text
zhenflow-craft-skills/
├── README.md
├── LICENSE
└── skills/
    ├── cinema-ui-craft/
    │   ├── SKILL.md
    │   └── references/
    │       ├── web-cinema-and-touch-ux.md
    │       └── gamepad-tv-fluid-motion.md
    ├── rust-edge-backend-craft/
    │   ├── SKILL.md
    │   └── references/
    │       ├── caching-and-singleflight.md
    │       ├── auth-session-and-security.md
    │       └── edge-caddy-cloudflare-bbr.md
    ├── media-streaming-resilience/
    │   ├── SKILL.md
    │   └── references/
    │       ├── web-player-self-healing.md
    │       └── native-switch-tv-playback.md
    └── engineering-debug-and-verification/
        ├── SKILL.md
        └── references/
            ├── property-and-ast-guards.md
            ├── production-debugging-playbook.md
            └── safe-release-and-ota.md
```

---

## 安装与使用

### 方式 1：安装到当前项目（团队共享）
```bash
git clone https://github.com/tiansongyu/zhenflow-craft-skills.git /tmp/zhenflow-craft-skills
mkdir -p .agents/skills
cp -r /tmp/zhenflow-craft-skills/skills/* .agents/skills/
```

### 方式 2：安装到本机全局（所有项目自动发现）
```bash
git clone https://github.com/tiansongyu/zhenflow-craft-skills.git ~/.zhenflow-craft-skills
mkdir -p ~/.agents/skills
for d in ~/.zhenflow-craft-skills/skills/*; do
  ln -sfn "$d" ~/.agents/skills/"$(basename "$d")"
done
```

### 方式 3：使用 `npx skills` CLI 安装
```bash
npx skills add tiansongyu/zhenflow-craft-skills
```

---

## License

MIT

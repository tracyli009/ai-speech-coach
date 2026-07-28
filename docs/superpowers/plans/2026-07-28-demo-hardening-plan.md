# Demo 加固(ASR 稳健性 + TTS 音质)Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 加固 `AI演讲教练-完整版.html` 的 ASR 可靠性与报告可信度,并为 Wow #3 接入 MiniMax 云端 TTS(带浏览器语音降级),为 6 天后的技术社区现场演示做准备。

**Architecture:** 单文件 vanilla JS 应用,不引入构建工具、不拆分文件。所有改动在原文件的内联 `<style>`/HTML/`<script>` 三个区域内进行,遵循现有的函数式、闭包内状态管理风格。

**Tech Stack:** 原生 HTML/CSS/JS,浏览器 `webkitSpeechRecognition`/`SpeechRecognition`(ASR,不变)、浏览器 `speechSynthesis`(TTS 降级路径)、MiniMax T2A v2 HTTP API(新增,TTS 主路径)、Anthropic Messages API(既有,报告生成)。

## Global Constraints

- 不引入新的 ASR 引擎/服务,继续使用浏览器 `webkitSpeechRecognition`/`SpeechRecognition`(`zh-CN`)。
- TTS 允许引入新依赖:MiniMax T2A v2 HTTP API —— `POST https://api.minimax.io/v1/t2a_v2`,`Authorization: Bearer <key>`,`Content-Type: application/json`。
- 保持单文件架构:所有改动都在 `AI演讲教练-完整版.html` 内联的 HTML/CSS/JS 中进行,不引入构建工具、不拆分成多个文件。
- 任何新增的 API Key 输入框,必须复用现有 `#apiKey` 字段的隐私模式:`type="password"`,仅存于页面内存(JS 变量/DOM `.value`),刷新即失效,不写 `localStorage`,不上传第三方。
- 界面文案与语音全程中文(`zh-CN`)。
- 本代码库没有自动化测试框架、构建步骤,也没有暴露的模块边界(整个业务逻辑是一个 IIFE,闭包内部变量在 DevTools 控制台不可见)。因此本计划的"验证步骤"一律是基于 Chrome 浏览器 + DevTools 的手动验证流程(观察真实 DOM/页面行为),不是自动化单元测试——这与 spec 里"预演驱动"的 QA 方式(见 `docs/superpowers/specs/2026-07-28-demo-hardening-design.md` 第 5 节)是一致的。
- 提交时只 `git add` 本计划涉及的具体文件路径,不使用 `git add -A` / `git add .`(仓库里还有其它未追踪的私有文件,如 `ziKzXgMe`、`ziyIOUTA`,不应被无意纳入版本控制)。

---

## File Structure

只涉及一个源文件:

- **Modify:** `AI演讲教练-完整版.html` —— 全部 7 个 Task 的改动都在这个文件里(样式在 `<style>` 块,标记在 `<body>`,逻辑在唯一的 `<script>` IIFE 内)。
- **Modify(仅 Task 7):** `deploy/index.html` —— 部署用副本,目前与源文件内容完全一致,在所有功能改动完成后一次性同步,避免每个 Task 都产生重复 diff。
- **Regenerate(仅 Task 7,不进 git):** `site.zip` —— 纯打包产物,由 `deploy/index.html` 现场生成,不建议纳入版本控制。

不新建任何文件,不拆分现有文件——现有单文件结构是刻意为"零构建、直接拖拽部署"设计的,拆分会增加部署风险,在 6 天时间窗口内不做。

---

### Task 1: ASR 错误处理与重连状态提示

**Files:**
- Modify: `AI演讲教练-完整版.html:84`(CSS,在 `#pauseBadge` 样式后新增 `#asrStatus`)
- Modify: `AI演讲教练-完整版.html:298`(HTML,在 `<div id="pauseBadge">` 后新增 `<div id="asrStatus">`)
- Modify: `AI演讲教练-完整版.html:402-412`(JS 状态变量区,新增 `asrRestartCount`、`asrRestartTimer`、`asrFatal`)
- Modify: `AI演讲教练-完整版.html:414-415`(JS,`$`/`esc` helper 之后新增 `setASRStatus()`)
- Modify: `AI演讲教练-完整版.html:577-601`(`setupRecognition()`:新增 `onerror`,重写 `onend` 加入 backoff,`onresult` 顶部重置状态)

**Interfaces:**
- Produces: `setASRStatus(state, msg)` —— `state` 为 `'ok' | 'reconnecting' | 'fatal'`,`msg` 为可选的提示文案。后续 Task 不依赖它,但供人工验证时观察。
- Consumes: 现有全局 `$(id)` helper、`SR`(SpeechRecognition 构造器)、`running` 布尔量、`recognition` 变量。

- [ ] **Step 1: 加 CSS 状态徽标样式**

在第 84 行 `#pauseBadge { ... }` 规则后面插入:

```css
  #asrStatus { display:none; position:fixed; top:74px; left:50%; transform:translateX(-50%); font-size:14px; font-weight:700; padding:8px 20px; border-radius:30px; z-index:40; }
  #asrStatus.reconnecting { display:block; background:rgba(251,191,36,.14); border:1px solid rgba(251,191,36,.5); color:var(--warn); }
  #asrStatus.fatal { display:block; background:rgba(248,113,113,.14); border:1px solid rgba(248,113,113,.5); color:var(--bad); }
```

- [ ] **Step 2: 加 HTML 状态徽标元素**

在第 298 行 `<div id="pauseBadge">⏸ 停顿 <span id="pauseSec">0.0</span>s</div>` 后面插入:

```html
  <div id="asrStatus"></div>
```

- [ ] **Step 3: 加状态变量与 `setASRStatus()` helper**

在第 402-412 行状态变量区(`let recognition, audioCtx, ...` 一带)找到这一行:

```js
  let recognition, audioCtx, analyser, micStream, recorder;
```

改为:

```js
  let recognition, audioCtx, analyser, micStream, recorder;
  let asrRestartCount = 0, asrRestartTimer = null, asrFatal = false;
```

然后在第 414-415 行 `$`/`esc` helper 定义之后插入:

```js
  function setASRStatus(state, msg) {
    const el = $('asrStatus');
    el.className = state === 'ok' ? '' : state;
    el.textContent = msg || '';
  }
```

- [ ] **Step 4: 改造 `setupRecognition()`**

找到第 577-601 行的 `setupRecognition()`(搜索 `function setupRecognition()`),把整个函数替换为:

```js
  function setupRecognition() {
    recognition = new SR();
    recognition.lang = 'zh-CN'; recognition.continuous = true; recognition.interimResults = true;
    recognition.onresult = (e) => {
      asrRestartCount = 0;
      setASRStatus('ok');
      let interim = '';
      for (let i = e.resultIndex; i < e.results.length; i++) {
        const t = e.results[i][0].transcript;
        if (e.results[i].isFinal) {
          const now = (performance.now() - startTime) / 1000;
          const clean = t.trim();
          if (clean) {
            sentences.push({ text: clean, t0: lastFinalTime, t1: now, conf: e.results[i][0].confidence || 0.9 });
            lastFinalTime = now;
          }
          finalText += t;
          charTimestamps.push([performance.now(), t.replace(/\s/g,'').length]);
          countFillers(t);
        } else interim += t;
      }
      renderTranscript(interim);
    };
    recognition.onerror = (e) => {
      const fatal = e.error === 'not-allowed' || e.error === 'audio-capture' || e.error === 'service-not-allowed';
      if (fatal) { asrFatal = true; setASRStatus('fatal', '⚠ 麦克风/识别权限异常，请检查浏览器设置'); }
      else setASRStatus('reconnecting', '🔄 语音识别重连中…');
    };
    recognition.onend = () => {
      if (!running || asrFatal) return;
      asrRestartCount++;
      clearTimeout(asrRestartTimer);
      asrRestartTimer = setTimeout(() => { try { recognition.start(); } catch(e) {} }, Math.min(300 * asrRestartCount, 3000));
    };
    recognition.start();
  }
```

(这一步只改 `onerror`/`onend` 逻辑和 `onresult` 开头两行,`onresult` 循环体本身先保持原样——Task 2 会再改一次循环体加纠错表。)

- [ ] **Step 5: 手动验证——可恢复错误(网络中断)路径**

1. 用桌面版 Chrome 打开 `AI演讲教练-完整版.html`,选一个题目,点「开始练习」,授权麦克风。
2. 打开 DevTools → Network 面板,把节流下拉框从 `No throttling` 切到 `Offline`。
3. 对着麦克风说几句话。
4. **预期**:几秒内页面顶部(pauseBadge 下方)出现黄色徽标「🔄 语音识别重连中…」;本地声学大盘(语速/音量/语调仪表盘)不受影响,继续正常摆动。
5. 把节流切回 `No throttling`,再说几句话。
6. **预期**:识别恢复正常出字后,徽标消失。

- [ ] **Step 6: 手动验证——致命错误(权限)路径**

1. 继续上一步的会话(或重新开始一个),点击 Chrome 地址栏左侧的站点信息图标 → 麦克风权限改为「阻止」。
2. 等待几秒(直到下一次识别重启周期触发)。
3. **预期**:徽标变为红色「⚠ 麦克风/识别权限异常，请检查浏览器设置」,且不再无限重试刷屏(打开 Console 确认没有大量重复报错)。
4. 注:不同 Chrome 版本对这个场景的具体报错码可能略有差异,只要能观察到"红色致命提示 + 停止无意义重试"这个行为即可判定通过。

- [ ] **Step 7: Commit**

```bash
cd ~/Claude/Projects/AI演讲教练
git add "AI演讲教练-完整版.html"
git commit -m "$(cat <<'EOF'
Add ASR error handling and reconnect status indicator

Web Speech API silently died on network errors with no on-screen
signal; the presenter had no way to know transcription had stopped.
EOF
)"
```

---

### Task 2: 排练驱动纠错表

**Files:**
- Modify: `AI演讲教练-完整版.html:394-400`(config 区,新增 `CORRECTIONS`)
- Modify: `AI演讲教练-完整版.html`(`setupRecognition()` 的 `onresult` 循环体内,`isFinal` 分支——Task 1 完成后此函数已改过一次,行号会有漂移,用下面的代码片段搜索定位)

**Interfaces:**
- Produces: `const CORRECTIONS = {}`(排练后手动填充的替换表)、`applyCorrections(text)` 函数。
- Consumes: Task 1 产出的 `setupRecognition()`。

- [ ] **Step 1: 加 `CORRECTIONS` 配置项与 `applyCorrections()` helper**

在第 394-400 行 config 区最后一行(`const CONNECTIVES = [...]`)后面插入:

```js
  // 排练后把实测的高频误识别词填进来，例如 { '爱因斯坦教练':'AI演讲教练' }
  const CORRECTIONS = {};
  function applyCorrections(text) {
    let out = text;
    for (const [wrong, right] of Object.entries(CORRECTIONS)) out = out.split(wrong).join(right);
    return out;
  }
```

- [ ] **Step 2: 在 `onresult` 里应用纠错**

在 `setupRecognition()` 内找到这一段(Task 1 之后应保持原样未变):

```js
        if (e.results[i].isFinal) {
          const now = (performance.now() - startTime) / 1000;
          const clean = t.trim();
          if (clean) {
            sentences.push({ text: clean, t0: lastFinalTime, t1: now, conf: e.results[i][0].confidence || 0.9 });
            lastFinalTime = now;
          }
          finalText += t;
          charTimestamps.push([performance.now(), t.replace(/\s/g,'').length]);
          countFillers(t);
        } else interim += t;
```

替换为:

```js
        if (e.results[i].isFinal) {
          const now = (performance.now() - startTime) / 1000;
          const raw = applyCorrections(t);
          const clean = raw.trim();
          if (clean) {
            sentences.push({ text: clean, t0: lastFinalTime, t1: now, conf: e.results[i][0].confidence || 0.9 });
            lastFinalTime = now;
          }
          finalText += raw;
          charTimestamps.push([performance.now(), raw.replace(/\s/g,'').length]);
          countFillers(raw);
        } else interim += t;
```

(interim 预览文字不做纠错——它每次事件都会整体重写,纠错在这里只会造成闪烁,没有意义;只对已经"定稿"的 final 片段生效。)

- [ ] **Step 3: 手动验证——机制本身工作正常(用临时测试词,验证后删除)**

1. 临时把 `CORRECTIONS` 改成 `const CORRECTIONS = { '你好': '您好' };`
2. 打开页面开始练习,清晰说出「你好」。
3. **预期**:实时字幕里显示的是「您好」而不是「你好」。
4. 验证通过后,把 `CORRECTIONS` 改回空对象 `{}`(真实的纠错词要等 Task 1 加固代码上线后的第一次真机排练实测收集,不在这次任务里编造)。

- [ ] **Step 4: Commit**

```bash
cd ~/Claude/Projects/AI演讲教练
git add "AI演讲教练-完整版.html"
git commit -m "$(cat <<'EOF'
Add rehearsal-driven ASR correction table

Empty by design — entries get added after the first live rehearsal
surfaces actual misrecognition patterns for this specific talk.
EOF
)"
```

---

### Task 3: 报告文本容错(prompt 提示 + 置信度加权选句)

**Files:**
- Modify: `AI演讲教练-完整版.html:396-397`(config 区,新增 `LOWCONF` 常量)
- Modify: `AI演讲教练-完整版.html:840`(`computeMetrics()` 内 per-sentence issue 判断,复用新常量)
- Modify: `AI演讲教练-完整版.html:899-907`(`computeMetrics()` 内 `scored` 打分公式)
- Modify: `AI演讲教练-完整版.html:943`(`callClaude()` 的 prompt 文案)

**Interfaces:**
- Produces: `LOWCONF`(数值常量,当前值 `0.72`,原本在两处硬编码,现在统一成一个常量)。
- Consumes: `sentences[].conf`、`s.issues`、`callClaude()` 现有的 prompt 拼接逻辑。Task 4 会复用这里新增的 `LOWCONF` 常量。

- [ ] **Step 1: 新增 `LOWCONF` 常量**

在第 397 行 `const PAUSE_SHOW = 2.0, VOL_SILENCE = 0.015;` 后面插入:

```js
  const LOWCONF = 0.72;   // 语音识别置信度低于此值时，报告与展示层都做弱化/降权处理
```

- [ ] **Step 2: 把已有的硬编码 `0.72` 换成 `LOWCONF`**

在 `computeMetrics()` 内找到第 840 行:

```js
      if (s.conf < 0.72) s.issues.push({t:'warn', txt:'吐字可更清晰'});
```

改为:

```js
      if (s.conf < LOWCONF) s.issues.push({t:'warn', txt:'吐字可更清晰'});
```

- [ ] **Step 3: 让低置信度句子更不容易被选为"金句/尬句"**

在 `computeMetrics()` 内找到第 899-907 行:

```js
    // best & worst sentence (local pick)
    const scored = sentences.filter(s=>s.chars>=6).map(s => ({
      s, bad: s.fillers*3 + (s.issues.some(i=>i.txt==='长句，建议拆分')?1:0) + (s.conf<0.72?1:0),
      good: s.chars*0.1 + (s.fillers===0?3:0) + s.conf*2
    }));
    scored.sort((a,b)=>b.bad-a.bad);
    const worst = scored.length ? scored[0].s : null;
    scored.sort((a,b)=>b.good-a.good);
    const best = scored.length ? scored.find(x=>x.s!==worst)?.s || scored[0].s : null;
```

替换为:

```js
    // best & worst sentence (local pick)
    // 低置信度句子可能是识别错误而非真实表达问题，用置信度给 bad/good 分数打折，
    // 降低它们被选中展示为"金句/尬句"的概率（避免把识别错的字当真截图）。
    const scored = sentences.filter(s=>s.chars>=6).map(s => {
      const confDamp = Math.min(1, s.conf / LOWCONF);
      return {
        s,
        bad: (s.fillers*3 + (s.issues.some(i=>i.txt==='长句，建议拆分')?1:0)) * confDamp,
        good: (s.chars*0.1 + (s.fillers===0?3:0) + s.conf*2) * confDamp
      };
    });
    scored.sort((a,b)=>b.bad-a.bad);
    const worst = scored.length ? scored[0].s : null;
    scored.sort((a,b)=>b.good-a.good);
    const best = scored.length ? scored.find(x=>x.s!==worst)?.s || scored[0].s : null;
```

注意:这个打分公式只在**没有填 Claude API Key**(本地智能分析降级路径)时生效——填了 Key 的话,`buildReport()` 会用 `ai.bestIndex`/`ai.worstIndex` 直接覆盖本地选句结果(见 `buildReport()` 里 `if (ai && sentences[ai.bestIndex]) { best = ... }`)。填 Key 场景下报告质量由 Step 4 的 prompt 容错来保证。

- [ ] **Step 4: prompt 加容错说明**

在 `callClaude()` 内找到第 943 行(prompt 模板字符串的第一句):

```js
`你是顶级演讲教练。演讲题目是「${TOPIC}」。以下是这段演讲的逐句转写和声学指标，请结合题目切题程度点评，返回严格 JSON（不要 markdown）：
```

改为:

```js
`你是顶级演讲教练。演讲题目是「${TOPIC}」。以下是这段演讲的逐句转写和声学指标，转写文本由语音识别自动生成，可能存在同音字或断句误差，请基于语义整体理解容错，不要逐字苛责用词准确性；请结合题目切题程度点评，返回严格 JSON（不要 markdown）：
```

- [ ] **Step 5: 手动验证——本地降级路径(不需要 API Key)**

1. 打开页面,**不填**「高级设置」里的 API Key,直接开始练习。
2. 练习中故意含糊/小声地说一句话(制造一个低置信度片段),同时清晰地说另外几句正常内容。
3. 结束练习,查看生成的报告。
4. **预期**:「本场金句」「最需要改的一句」(`#bestQ`/`#worstQ`,可在 DevTools 里 `document.getElementById('bestQ').textContent` 查看)优先选中的是清晰的句子,而不是那句含糊带过的低置信度片段(除非清晰句子数量不够,退而选低置信度句子也是可接受的兜底行为)。

- [ ] **Step 6: 手动验证——Claude 路径(需要真实 API Key,可选)**

如果手头有可用的 Anthropic API Key:在「高级设置」里粘贴,重复上面的测试,确认报告点评没有对识别错误的字词做逐字苛责的措辞(比如不会说"『某某词』这个用词很奇怪"这类明显针对 ASR 误读的评语)。如果暂时没有 Key,这一步留到第一次真机排练(spec 第 5 节 Day 1-2)时用真实 Key 一起验证。

- [ ] **Step 7: Commit**

```bash
cd ~/Claude/Projects/AI演讲教练
git add "AI演讲教练-完整版.html"
git commit -m "$(cat <<'EOF'
Add confidence-aware quote selection and ASR-tolerant report prompt

Reduces the chance a misrecognized sentence gets showcased as a
"best/worst quote" on the big screen during the coach report.
EOF
)"
```

---

### Task 4: 转写与时间轴的置信度弱化展示

**Files:**
- Modify: `AI演讲教练-完整版.html`(CSS,新增 `.lowconf`)
- Modify: `AI演讲教练-完整版.html`(`renderTranscript()`)
- Modify: `AI演讲教练-完整版.html:1029-1038`(`renderReport()` 内的 timeline 模板)

**Interfaces:**
- Consumes: Task 3 产出的 `LOWCONF` 常量、`sentences[].conf`、`markFillers()`。
- Produces: CSS class `.lowconf`(通用样式,transcript 和 timeline 共用)。

- [ ] **Step 1: 加 `.lowconf` 样式**

在 `.interim { color:var(--muted); }` 规则(第 80 行)后面插入:

```css
  .lowconf { opacity:.55; border-bottom:1px dotted var(--muted); }
```

- [ ] **Step 2: 改造 `renderTranscript()` 按句渲染并标记低置信度**

找到这个函数(搜索 `function renderTranscript`):

```js
  function renderTranscript(interim) {
    const el = $('transcript');
    el.innerHTML = '<span>'+markFillers(finalText)+'</span>' +
      (interim ? '<span class="interim">'+esc(interim)+'</span>' : '');
    el.scrollTop = el.scrollHeight;
  }
```

替换为:

```js
  function renderTranscript(interim) {
    const el = $('transcript');
    el.innerHTML = sentences.map(s => {
      const low = s.conf < LOWCONF;
      return `<span class="${low?'lowconf':''}"${low?' title="AI 对这段不太确定"':''}>${markFillers(s.text)}</span>`;
    }).join(' ') + (interim ? '<span class="interim">'+esc(interim)+'</span>' : '');
    el.scrollTop = el.scrollHeight;
  }
```

(改动点:原来渲染的是扁平的 `finalText` 字符串,现在改成按 `sentences` 数组逐句渲染,因为置信度是逐句记录的,`finalText` 里没有这个信息。行为上唯一的差异是:`finalText` 里包含的空白/被过滤掉的片段不会再出现在字幕里——这些片段本来就是空字符串,没有可见影响。)

- [ ] **Step 3: timeline 也加低置信度样式**

在 `renderReport()` 内找到第 1029-1038 行:

```js
    $('timeline').innerHTML = sentences.length ? sentences.map((s,i) => `
      <div class="tl-item" data-i="${i}">
        <div class="tl-time">${fmt(s.t0)}</div>
        <div class="tl-body">
          <div class="tl-text">${markFillers(s.text)}</div>
          <div class="tl-tags">${s.issues.map(x=>`<span class="tag ${x.t}">${x.txt}</span>`).join('')}
            <span class="tag" style="color:var(--muted)">${s.cpm} 字/分</span></div>
        </div>
        <div class="tl-play">▶</div>
      </div>`).join('') : '<div class="placeholder">未捕捉到有效语句</div>';
```

替换为:

```js
    $('timeline').innerHTML = sentences.length ? sentences.map((s,i) => {
      const low = s.conf < LOWCONF;
      return `
      <div class="tl-item" data-i="${i}">
        <div class="tl-time">${fmt(s.t0)}</div>
        <div class="tl-body">
          <div class="tl-text${low?' lowconf':''}"${low?' title="AI 对这段不太确定"':''}>${markFillers(s.text)}</div>
          <div class="tl-tags">${s.issues.map(x=>`<span class="tag ${x.t}">${x.txt}</span>`).join('')}
            <span class="tag" style="color:var(--muted)">${s.cpm} 字/分</span></div>
        </div>
        <div class="tl-play">▶</div>
      </div>`;
    }).join('') : '<div class="placeholder">未捕捉到有效语句</div>';
```

- [ ] **Step 4: 手动验证**

1. 开始练习,故意含糊说一句话、清晰说另外几句。
2. **预期(练习中)**:实时字幕里那句含糊的话呈现半透明+虚线下划线(`.lowconf`),鼠标悬停能看到「AI 对这段不太确定」提示;清晰的句子正常显示。
3. 结束练习进入报告页,滚动到「逐句诊断时间轴」。
4. **预期**:同一句含糊的话在时间轴里也是弱化样式,其余正常。

- [ ] **Step 5: Commit**

```bash
cd ~/Claude/Projects/AI演讲教练
git add "AI演讲教练-完整版.html"
git commit -m "$(cat <<'EOF'
Dim low-confidence ASR segments in transcript and timeline

Turns recognition uncertainty into a visible, honest signal instead
of silently showing possibly-wrong text as fact.
EOF
)"
```

---

### Task 5: TTS Key 输入框(高级设置 UI)

**Files:**
- Modify: `AI演讲教练-完整版.html:241-245`(`<details class="adv">` 面板)

**Interfaces:**
- Produces: `<input id="ttsKey">`(DOM 元素,Task 6 读取其 `.value`)。
- Consumes: 现有的 `details.adv input` CSS 规则(第 46-49 行,通用选择器,无需为新输入框单独加样式)。

- [ ] **Step 1: 加第二个 Key 输入框**

找到第 241-245 行:

```html
    <details class="adv">
      <summary>⚙️ 高级设置（可选：接入 Claude 生成真实 AI 点评）</summary>
      <input type="password" id="apiKey" placeholder="粘贴 Anthropic API Key（sk-ant-…），留空则使用本地智能分析">
      <div class="tip">Key 仅保存在本页内存中，刷新即失效，不会被存储或上传到第三方。</div>
    </details>
```

替换为:

```html
    <details class="adv">
      <summary>⚙️ 高级设置（可选：接入 Claude 点评 + MiniMax 示范朗读）</summary>
      <input type="password" id="apiKey" placeholder="粘贴 Anthropic API Key（sk-ant-…），留空则使用本地智能分析">
      <input type="password" id="ttsKey" placeholder="粘贴 MiniMax API Key（可选），留空则使用浏览器语音朗读">
      <div class="tip">Key 仅保存在本页内存中，刷新即失效，不会被存储或上传到第三方。</div>
    </details>
```

- [ ] **Step 2: 手动验证**

1. 打开页面,展开「⚙️ 高级设置」。
2. **预期**:看到两个样式一致的密码输入框(apiKey 在上,ttsKey 在下),都是圆角深色背景、遮罩输入。
3. 在 ttsKey 里随便输入几个字符,刷新页面。
4. **预期**:两个输入框都变回空白(没有被持久化)。

- [ ] **Step 3: Commit**

```bash
cd ~/Claude/Projects/AI演讲教练
git add "AI演讲教练-完整版.html"
git commit -m "$(cat <<'EOF'
Add MiniMax TTS key input to advanced settings panel

Reuses the existing in-memory-only key UI pattern already used for
the Anthropic API key.
EOF
)"
```

---

### Task 6: 接入 MiniMax TTS(带浏览器语音降级)

**Files:**
- Modify: `AI演讲教练-完整版.html:1245-1261`(`zhVoice`/`pickVoice`/`speakAI` 区域)

**Interfaces:**
- Consumes: Task 5 的 `#ttsKey` 输入框、既有的 `$('playAI')` 按钮(调用点 `$('playAI').onclick = () => speakAI(rep.rewrite);`,位于 `renderReport()` 第 1022 行,**本任务不需要改这一行**,`speakAI` 的函数签名保持 `speakAI(text)` 不变)、既有的 `zhVoice`/`speechSynthesis`。
- Produces: `hexToBlob(hex, mime)`、`speakBrowser(text)`、重写后的异步 `speakAI(text)`、状态变量 `ttsLoading`、`ttsAudioEl`。

- [ ] **Step 1: 重写 TTS 播放区域**

找到第 1245-1261 行(从 `let zhVoice = null;` 到 `speakAI` 函数结束):

```js
  let zhVoice = null;
  function pickVoice() {
    const vs = speechSynthesis.getVoices();
    zhVoice = vs.find(v=>/zh[-_]CN/i.test(v.lang) && /Xiaoxiao|Yunxi|Mei|Ting|Google/i.test(v.name))
           || vs.find(v=>/zh[-_]CN/i.test(v.lang)) || vs.find(v=>/^zh/i.test(v.lang)) || null;
  }
  speechSynthesis.onvoiceschanged = pickVoice; pickVoice();

  function speakAI(text) {
    if (!text) return;
    if (audioEl) audioEl.pause();
    speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(text);
    if (zhVoice) u.voice = zhVoice;
    u.lang = 'zh-CN'; u.rate = 0.92; u.pitch = 1.05; u.volume = 1;
    speechSynthesis.speak(u);
  }
```

整体替换为:

```js
  let zhVoice = null;
  function pickVoice() {
    const vs = speechSynthesis.getVoices();
    zhVoice = vs.find(v=>/zh[-_]CN/i.test(v.lang) && /Xiaoxiao|Yunxi|Mei|Ting|Google/i.test(v.name))
           || vs.find(v=>/zh[-_]CN/i.test(v.lang)) || vs.find(v=>/^zh/i.test(v.lang)) || null;
  }
  speechSynthesis.onvoiceschanged = pickVoice; pickVoice();

  const TTS_VOICE_ID = 'Chinese (Mandarin)_Lyrical_Voice';
  let ttsLoading = false, ttsAudioEl = null;

  function hexToBlob(hex, mime) {
    const bytes = new Uint8Array(hex.length / 2);
    for (let i = 0; i < bytes.length; i++) bytes[i] = parseInt(hex.substr(i*2, 2), 16);
    return new Blob([bytes], { type: mime });
  }

  function speakBrowser(text) {
    if (audioEl) audioEl.pause();
    if (ttsAudioEl) { ttsAudioEl.pause(); ttsAudioEl = null; }
    speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(text);
    if (zhVoice) u.voice = zhVoice;
    u.lang = 'zh-CN'; u.rate = 0.92; u.pitch = 1.05; u.volume = 1;
    speechSynthesis.speak(u);
  }

  async function speakAI(text) {
    if (!text || ttsLoading) return;
    const ttsKey = $('ttsKey').value.trim();
    if (!ttsKey) { speakBrowser(text); return; }

    if (audioEl) audioEl.pause();
    if (ttsAudioEl) { ttsAudioEl.pause(); ttsAudioEl = null; }
    speechSynthesis.cancel();

    const btn = $('playAI');
    const originalLabel = btn.textContent;
    btn.textContent = '🔄 合成中…'; btn.disabled = true; ttsLoading = true;
    try {
      const r = await fetch('https://api.minimax.io/v1/t2a_v2', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer ' + ttsKey },
        body: JSON.stringify({
          model: 'speech-2.8-hd',
          text,
          stream: false,
          voice_setting: { voice_id: TTS_VOICE_ID, speed: 1.0, vol: 1.0, pitch: 0 },
          audio_setting: { sample_rate: 32000, bitrate: 128000, format: 'mp3', channel: 1 },
          output_format: 'hex'
        })
      });
      if (!r.ok) throw new Error('tts http ' + r.status);
      const data = await r.json();
      if (data.base_resp?.status_code !== 0 || !data.data?.audio) throw new Error(data.base_resp?.status_msg || 'tts failed');
      ttsAudioEl = new Audio(URL.createObjectURL(hexToBlob(data.data.audio, 'audio/mp3')));
      ttsAudioEl.play();
    } catch (e) {
      speakBrowser(text);
    } finally {
      btn.textContent = originalLabel; btn.disabled = false; ttsLoading = false;
    }
  }
```

注意:MiniMax 官方文档给出的 Chinese 示例 voice_id 里也有 `Chinese (Mandarin)_HK_Flight_Attendant` 等其它选项——如果排练时觉得 `Chinese (Mandarin)_Lyrical_Voice` 的语气不合适,直接改 `TTS_VOICE_ID` 这一个常量即可,不用改其它代码。如果你的 MiniMax 账号走的是旧版 `api.minimaxi.chat` + `GroupId` 鉴权方式(控制台会显示你实际可用的 endpoint),把 fetch 的 URL 和 headers 换成控制台里给的实际值。

- [ ] **Step 2: 手动验证——未填 Key,直接走浏览器降级**

1. 完成一次练习进入报告页,**不填** ttsKey。
2. 点击「▶ 听 AI 怎么讲」。
3. **预期**:立即(无「合成中」等待)用浏览器语音朗读改写句,和 Task 6 之前的行为一致。

- [ ] **Step 3: 手动验证——Key 无效时优雅降级**

1. 在 ttsKey 里粘贴一个明显无效的字符串(比如 `invalid-key-test`)。
2. 点击「▶ 听 AI 怎么讲」。
3. **预期**:按钮短暂显示「🔄 合成中…」并禁用,请求失败后自动回退到浏览器语音朗读,按钮恢复原文案和可点击状态,页面没有报错弹窗或卡死。

- [ ] **Step 4: 手动验证——真实 Key(需要账号,建议留到第一次真机排练)**

如果手头有真实可用的 MiniMax API Key:粘贴后点击播放,确认能听到中文语音朗读改写句、音色是否合感染力预期。如果暂时没有 Key,这一步和 Task 3 的 Claude Key 验证一起,放到 spec 第 5 节 Day 1-2 的第一次真机排练里做。

- [ ] **Step 5: Commit**

```bash
cd ~/Claude/Projects/AI演讲教练
git add "AI演讲教练-完整版.html"
git commit -m "$(cat <<'EOF'
Integrate MiniMax TTS for the AI demo readout with browser fallback

Replaces the robotic browser-only voice at the Wow #3 climax moment;
any missing key or API failure falls back to the previous behavior
so the feature can never hard-fail on stage.
EOF
)"
```

---

### Task 7: 打包部署 & 最终检查清单

**Files:**
- Modify: `deploy/index.html`(与源文件同步)
- Regenerate(不进 git): `site.zip`

**Interfaces:**
- Consumes: Task 1-6 完成后的最终版 `AI演讲教练-完整版.html`。
- Produces: 无新代码符号,纯打包操作。

- [ ] **Step 1: 同步部署副本**

```bash
cd ~/Claude/Projects/AI演讲教练
cp "AI演讲教练-完整版.html" "deploy/index.html"
diff "AI演讲教练-完整版.html" "deploy/index.html" && echo "同步成功，内容一致"
```

- [ ] **Step 2: 重新打包 site.zip**

```bash
cd ~/Claude/Projects/AI演讲教练/deploy
zip -j ../site.zip index.html
cd ..
unzip -l site.zip
```

预期:zip 里只有一个 `index.html`,大小和 `deploy/index.html` 一致。

- [ ] **Step 3: 端到端真机排练检查清单(对应 spec 第 5 节)**

不是自动化步骤,是给主讲人的排练检查表——建议每次真机排练都过一遍:

- [ ] 完整走一遍流程:选题 → 倒计时 → 讲 60 秒 → 停止 → 报告 → 「听 AI 怎么讲」→「再来一次」
- [ ] 断网测试:排练中途切 DevTools Network 为 Offline,确认「🔄 语音识别重连中…」正常出现,声学大盘不受影响
- [ ] 不填任何 Key,确认本地降级报告 + 浏览器语音降级都能正常跑完整个流程,不报错、不卡死
- [ ] 填真实 Claude Key + 真实 MiniMax Key,确认云端报告点评和云端语音都符合预期音质/内容
- [ ] 记录本次排练里被识别错的高频词,回到 Task 2 的 `CORRECTIONS` 里补充条目,重新走一遍 Step 1-2 打包流程

- [ ] **Step 4: Commit(仅 deploy 副本;site.zip 不纳入版本控制)**

```bash
cd ~/Claude/Projects/AI演讲教练
git add "deploy/index.html"
git commit -m "$(cat <<'EOF'
Sync deploy copy with the hardened build

site.zip is regenerated locally from this file but not tracked in
git — it's a pure packaging artifact, trivially reproducible.
EOF
)"
```

---

## Self-Review Notes

- **Spec 覆盖检查**:spec 第 3.1(ASR 稳健性)→ Task 1;第 3.2(报告文本容错)→ Task 3;第 3.3(置信度弱化展示)→ Task 4;第 3.4(排练纠错表)→ Task 2;第 3.5(TTS 接入)→ Task 5+6;spec 第 5 节(测试节奏)→ 融入各 Task 的验证步骤 + Task 7 的排练检查清单。spec 提到的"本地声学指标不受 ASR 影响"这一点不需要额外代码改动(现状已经如此,`loop()` 里的音量/语调计算本就不依赖 `recognition`),已在 Task 1 验证步骤里作为预期结果显式检查,不需要单独的 Task。
- **占位符扫描**:`CORRECTIONS`/`applyCorrections` 起始为空对象是设计如此(排练驱动填充),行为(空表 = 不做任何替换)明确且可验证,不是"TBD"式占位符。所有代码块都是可直接使用的完整实现,没有"add error handling here"之类的空话。
- **类型/命名一致性检查**:`speakAI(text)` 的函数签名在 Task 6 前后保持不变,`renderReport()` 里的调用点 `$('playAI').onclick = () => speakAI(rep.rewrite);` 不需要改动;`LOWCONF` 常量名在 Task 3 引入后,Task 4 直接复用同一个名字,没有出现 `LOWCONF`/`LOW_CONF` 之类的不一致拼写。

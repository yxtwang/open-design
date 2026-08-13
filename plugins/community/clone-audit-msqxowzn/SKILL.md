# Clone Audit

- Project: /Users/yxtwang/Library/Application Support/Open Design/namespaces/release-stable/data/projects/c52053e6-e5cb-446d-a055-ed1564393907
- Scanned files: 15
- Findings: 32

## 保真度硬伤（字体 / 图片 / 颜色）
- :0 · fonts not self-hosted · `original uses custom fonts (JetBrains Mono, Noto Sans SC) but the clone ships no local font files — run asset-harvest and link fonts/fonts.css`
- :0 · images not harvested · `original loaded 4 images but the clone ships zero local image files — placeholders/gradients are not a clone`
- :0 · palette mismatch: body backgroundColor · `original computed rgb(8, 9, 10) (rgb 8,9,10) not found anywhere in clone css/html — copy the exact value from recon, do not eyeball`
- :0 · palette mismatch: body color · `original computed rgb(249, 250, 251) (rgb 249,250,251) not found anywhere in clone css/html — copy the exact value from recon, do not eyeball`

## 追踪脚本 / 统计像素
- .od-skills/web-clone-57547e3276/SKILL.md:155 · Google Tag Manager · `googletagmanager`

## 原站品牌残留
- .file-versions/36e27c64a07e09ce9a2d720f/0001-169b0275-824f-4efc-83d1-37257032c4f3.html:35 · brand residue: UUMit · `UUMit`
- .file-versions/36e27c64a07e09ce9a2d720f/0001-169b0275-824f-4efc-83d1-37257032c4f3.html:36 · brand residue: UUMit · `UUMit`
- .file-versions/36e27c64a07e09ce9a2d720f/0001-169b0275-824f-4efc-83d1-37257032c4f3.html:39 · brand residue: UUMit · `UUMit`
- .file-versions/36e27c64a07e09ce9a2d720f/0001-169b0275-824f-4efc-83d1-37257032c4f3.html:43 · brand residue: UUMit · `UUMit`
- .file-versions/36e27c64a07e09ce9a2d720f/0001-169b0275-824f-4efc-83d1-37257032c4f3.html:46 · brand residue: UUMit · `UUMit`

## 日文残留
- 未发现

## TODO / 占位内容
- .file-versions/36e27c64a07e09ce9a2d720f/manifest.json:13 · TODO / placeholder content · `todo`
- .file-versions/36e27c64a07e09ce9a2d720f/manifest.json:13 · TODO / placeholder content · `Todo`
- .od-skills/web-clone-57547e3276/SKILL.md:265 · TODO / placeholder content · `TODO`
- .od-skills/web-clone-57547e3276/SKILL.md:280 · TODO / placeholder content · `TODO`
- .od-skills/web-clone-57547e3276/references/deliverables.md:137 · TODO / placeholder content · `TODO`
- .od-skills/web-clone-57547e3276/references/design-dna.md:41 · TODO / placeholder content · `TODO`

## 外部依赖 / 外链风险
- .file-versions/36e27c64a07e09ce9a2d720f/0001-169b0275-824f-4efc-83d1-37257032c4f3.html:49 · external URL · `https://fonts.googleapis.com`
- .file-versions/36e27c64a07e09ce9a2d720f/0001-169b0275-824f-4efc-83d1-37257032c4f3.html:50 · external URL · `https://fonts.gstatic.com`
- .file-versions/36e27c64a07e09ce9a2d720f/0001-169b0275-824f-4efc-83d1-37257032c4f3.html:51 · external URL · `https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&family=Noto+Sans+SC:wght@400;500;600;700&`
- .od-skills/web-clone-57547e3276/SKILL.md:64 · external URL · `https://raw.githubusercontent.com/`
- .od-skills/web-clone-57547e3276/SKILL.md:171 · external URL · `http://127.0.0.1:`
- .od-skills/web-clone-57547e3276/SKILL.md:176 · external URL · `http://127.0.0.1:`
- .od-skills/web-clone-57547e3276/SKILL.md:183 · external URL · `http://127.0.0.1:`
- .od-skills/web-clone-57547e3276/references/design-dna.md:7 · external URL · `https://github.com/zanwei/design-dna`
- .od-skills/web-clone-57547e3276/references/effect-extraction.md:6 · external URL · `https://github.com/lixiaolin94/skills`
- .od-skills/web-clone-57547e3276/references/marbles-case.md:3 · external URL · `https://chiuhans111.github.io/marbles/`
- .od-skills/web-clone-57547e3276/references/static-mirror.md:38 · external URL · `https://use.typekit.net/`
- .od-skills/web-clone-57547e3276/references/static-mirror.md:49 · external URL · `https://use.typekit.net/`
- .od-skills/web-clone-57547e3276/references/static-mirror.md:51 · external URL · `https://use\.typekit\.net/`
- package-lock.json:13 · external URL · `https://registry.npmmirror.com/fsevents/-/fsevents-2.3.2.tgz`
- package-lock.json:27 · external URL · `https://registry.npmmirror.com/playwright/-/playwright-1.62.1.tgz`
- package-lock.json:45 · external URL · `https://registry.npmmirror.com/playwright-core/-/playwright-core-1.62.1.tgz`

## 结论
- 需要处理上面的残留项后再声明可部署。

## Provenance

Formalized by Open Design from candidate e3e22495-f401-4e43-9b6d-5b20d3adaf20.

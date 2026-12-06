# knowledge-video-maker-assets

`knowledge-video-maker` 技能用的素材包。技能本身要满足上架平台“单个文件不超过 512 KB、整包不超过 3 MB”的限制，所以字体和配乐不放在技能里，技能第一次运行时用 npm 取这个包（`scripts/assets.mjs`），走使用者自己配置的 npm 源。

```
assets/
  fonts/   思源宋体 Black、思源黑体 Regular 和 Bold 的子集（GB2312 加 ASCII），SIL Open Font License 1.1
  music/   Scott Buckley 的十首曲子各约 101 秒的片段，CC BY 4.0；catalog.json 记着拍点、小节线和出处
tools/
  music/   量节拍、剪片段、维护曲库用的脚本（不随 npm 包发布）
```

## 许可

- **字体**：Noto Serif SC、Noto Sans SC，取自 <https://github.com/google/fonts>，SIL Open Font License 1.1。许可原文在 `assets/fonts/OFL-NotoSerifSC.txt`、`assets/fonts/OFL-NotoSansSC.txt`。这里是子集，属于许可里的“修改版”。
- **配乐**：十首都由 Scott Buckley 创作，取自 <https://www.scottbuckley.com.au/library/>，[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)。可商用，条件是署名。每首是原曲的片段，截短并调了响度，属于许可里的“修改版”，要注明。署名格式由作者规定，例如：

  ```
  'Eclipse' by Scott Buckley - released under CC-BY 4.0. www.scottbuckley.com.au
  ```

  每首的出处、取原曲的位置和改动记在 `assets/music/README.md` 和 `catalog.json`。发布用这些曲子做的视频时，把署名行写进简介或文案。

再分发这个包时，保留 `README.md`、两份 OFL 许可原文和 `assets/music/README.md`。

## 重新生成

见 `assets/fonts/README.md`（字体的子集化命令）和 `tools/music/README.md`（曲库怎么量、怎么剪）。改完内容后升 `package.json` 里的版本号，并把新的 tarball 的 SHA-256 写进技能的 `scripts/assets.mjs`。

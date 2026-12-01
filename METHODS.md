# 方法 · Methods

本版依館方 IIIF 順序編號，涵蓋 1 冊、13 幅。每幅記來源畫布、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。逐幅辨認裝幀、可辨藏印及本面字跡。書目欄分題名、署名、卷數及小字註，旁側片假名、返點和題名前墨圈在結構化檔依原位置定位。篇末漢文從 p0010L 延至 p0011R。保留原字形與可辨墨色；背透不入正文。

依京都底本影像逐幅辨讀本體、筆跡與小註；同名 NDL 刊本的機器文字僅用於選題比對。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 13 canvases were inspected against the source images with AI assistance. The transcription was prepared from the Kyoto images by direct AI-assisted visual reading. OCR of the related NDL editions was consulted separately when checking for duplicate coverage.The structured files preserve separate title, credit, extent, and annotation fields, with original positions for marginal katakana, reading-order marks, and selection circles. The afterword runs from p0010L to p0011R. Faint show-through from the reverse is identified separately. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00005188) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00005188/manifest.json)

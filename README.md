# TCP 封包模擬 TCP Simulator

離散事件 TCP 模擬：三次握手、滑動視窗、遺失/損壞、逾時與快速重傳、擁塞控制、四次揮手。

## 功能
- 序列圖（seq/ack 序號、遺失標記）、播放/暫停/單步/速度
- 可調 rwnd、遺失率、損壞率、資料段數；情境：正常/快速重傳/逾時/高遺失率
- TCP Reno 風格擁塞控制（slow start / congestion avoidance / fast recovery）cwnd 圖表
- 統計：已確認段數、重傳、逾時、快速重傳、dup ACK、SRTT/RTO 估計、吞吐量

## 範圍
教學簡化模型：單向傳輸、MSS=100、無 SACK/延遲 ACK/ECN/BBR。單一 `index.html`、無外部依賴。

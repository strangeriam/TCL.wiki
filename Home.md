
## Log 檔內容
![image](https://github.com/strangeriam/TCL/assets/64244191/d9d1ae46-3198-40fa-9d2f-cabe91ed0cde)

Step 1
#; ###########################
#; 從 Log 檔名取得
#; 1: Log 檔名清單 (::file_list)
#; 2: Log 檔案總數 (::file_num)
#; ###########################
`set ::sn_list ""`
`for {set i 1} {$i <= $::file_num} {incr i} {`
	`set j [expr $i -1]`
	`append ::sn_list "[lindex [string map {_ " "} [lindex $::file_list $j]] 0] "`
`}`

`set ::sn_num [llength $::sn_list]`

Step 2
#; ###########################
#; 從 Log 檔名取得
#; 1: SN 清單 (::sn_list)
#; 2: SN 總數 (::sn_num)
#; ###########################

## 建立 SN 清單
`set ::sn_list ""`
`for {set i 1} {$i <= $::file_num} {incr i} {`
	`set j [expr $i -1]`
	`append ::sn_list "[lindex [string map {_ " "} [lindex $::file_list $j]] 0] "`
`}`

`set ::sn_num [llength $::sn_list]`

Step 3: 產生報告 .csv
#; #############################################################
#; 製作 Report.csv 檔
#; Step 1: 產生 CSV 檔.
#; Step 2: 從 Log 檔內取得各 SN 的 TX & RX Throughput and RSSI 值.
#; #############################################################
`set filename_csv "report\_$::buildDate\_[clock format [clock seconds] -format %H%M%S].csv"`
`set ::cpk_report_path "data/cpk_report/$filename_csv"`
`set csv_fd [open $::cpk_report_path a+]`

`puts $csv_fd "sn,throughput_tx,throughput_rx,rssi"`

`for {set i 1} {$i <= $::file_num} {incr i} {`
	`set filename "$::cpk_log_path/[lindex $::file_list [expr $i -1]]"`

	`set fd [open $filename r]`
	`set value [read $fd]`
	`close $fd`

	`set throughput_tx ""`
	`regexp -linestop {Throughput TX Data/Rate:.*} $value throughput_tx`

	`set throughput_rx ""`
	`regexp -linestop {Throughput RX Data/Rate:.*} $value throughput_rx`

	`set value_rssi ""`
	`regexp -linestop {RSSI \(dBm\):.*} $value value_rssi`

	`puts $csv_fd "[lindex $::sn_list [expr $i - 1]],[lindex $throughput_tx 5],[lindex $throughput_rx 5],[lindex $value_rssi 2]"`
`}`

`close $csv_fd`

Step 4: Report
![image](https://github.com/strangeriam/TCL/assets/64244191/145ffa6b-350c-42cf-90b4-89133423d363)



## Log 檔內容
![image](https://github.com/strangeriam/TCL/assets/64244191/d9d1ae46-3198-40fa-9d2f-cabe91ed0cde)



## Step 1: 建立 SN 清單
``set ::sn_list ""``
``for {set i 1} {$i <= $::file_num} {incr i} {``
	``set j [expr $i -1]``
	``append ::sn_list "[lindex [string map {_ " "} [lindex $::file_list $j]] 0] "``
``}``

`set ::sn_num [llength $::sn_list]`

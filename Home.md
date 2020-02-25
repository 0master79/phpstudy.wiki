
`<?php
	$a = '123';

	$b = '1234';

	$preg1 = '/123$/'; // 用双斜杠定位要做正则匹配的内容,$符号强制最后字符结尾

	$result1 = preg_match($preg1,$a);

	echo $result1.'<br />'; //如果$result匹配到，那么返回 true  1；

	$result2 = preg_match($preg1,$b);

	echo $result2.'<br />';

?>`
执行结果：

1

0


'<?php
	$a = '12366';

	$b = '234';

	$preg1 = '/^987/'; //  ^符号强制以首个字符开头的匹配

	$result1 = preg_match($preg1,$a);

	echo 'Re1:'.$result1.'<br />';

	$result2 = preg_match($preg1,$b);

	echo 'Re2:'.$result2.'<br />';
	
	$c = '123';

	$d = '234adfs';

	$preg2 = '/[^123]/'; //  ^符号在中括号内表示非[]内的内容

	$result3 = preg_match($preg2,$c);

	echo 'Re3:'.$result3.'<br />';

	$result4 = preg_match($preg2,$d);

	echo 'Re4:'.$result4.'<br />';
	
	$e = 'abcdef';

	$f = 'bdefhhabc';

	$g = 'defhhabc';

	$preg3 = '/^[abc]/'; //  ^符号在中括号外表示以[]内的某一个字符开始

	$result5 = preg_match($preg3,$e);

	echo 'Re5:'.$result5.'<br />';

	$result6 = preg_match($preg3,$f);

	echo 'Re6:'.$result6.'<br />';

	$result7 = preg_match($preg3,$g);

	echo 'Re7:'.$result7.'<br />';

?>'

执行结果：
Re1:0
Re2:0
Re3:0
Re4:1
Re5:1
Re6:1
Re7:0

'<?php
	$a = 'http';

	$b = 'https';

	$preg1 = '/http*/'; //  *符号，通配符，匹配他前面的表达式0次或者多次

	$result1 = preg_match($preg1,$a);

	echo $result1.'<br />';

	$result2 = preg_match($preg1,$b);

	echo $result2.'<br />';

?>'
执行结果：
1
1
'<?php
	$a = 'http';

	$b = 'https';

	$preg1 = '/http*/'; //  *符号，通配符，匹配他前面的字符0次或者多次	
					
	$result1 = preg_match($preg1,$a);

	echo 'Result1:'.$result1.'<br />';

	$result2 = preg_match($preg1,$b);

	echo 'Result2:'.$result2.'<br />';

	$c = 'htt://192.168.182.64/lephp0preg.php';

	$preg2 = '/httpd*/'; //* 号不能匹配任意字符很多个,这里 字符 d 可以0次或者多次，但是http必须有一次

	$result3 = preg_match($preg1,$c);//* 号不能匹配任意字符很多个
	
	echo 'Result3:'.$result3.'<br />';

	$result4 = preg_match($preg2,$c);

	echo 'Result4:'.$result4.'<br />';

	$preg3 = '/ht.*/';  //如果要匹配所有(除换行符\n)外所有字符用点星表达：.*

	$result5 = preg_match($preg3,$c); 

	echo 'Result5:'.$result5.'<br />';
	
?>'
执行结果 ：
Result1:1
Result2:1
Result3:1
Result4:0
Result5:1

'<?php
	$a = 'http';

	$b = 'https';

	$c = 'cssddfahttpssssssssss';

	$preg1 = '/tps+/'; //  +符号，匹配他前面的字符1次或者多次
		
	$result1 = preg_match($preg1,$a); 

	echo 'Result1:'.$result1.'<br />';

	$result2 = preg_match($preg1,$b); 

	echo 'Result2:'.$result2.'<br />';

	$result3 = preg_match($preg1,$c); 

	echo 'Result3:'.$result3.'<br />';
?>'
执行结果 ：
Result1:0
Result2:1
Result3:1

'<?php
	$a = '12366abca';

	$b = '234bca';

	$c = '234bcaa';

	$preg1 = '/a{2}/'; //  {}符号内数字，表示要匹配连续次数

	$result1 = preg_match($preg1,$a);

	echo 'Re1:'.$result1.'<br />';

	$result2 = preg_match($preg1,$b);

	echo 'Re2:'.$result2.'<br />';

	$result3 = preg_match($preg1,$c);

	echo 'Re3:'.$result3.'<br />';

?>'
执行结果 ：
Re1:0
Re2:0
Re3:1
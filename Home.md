Welcome to the PHP wiki!
<?php
	$ar2=array(0,1,2,3);
	$ar1=array(array("9001","9002","9003"),array("grace","purple","dade"),array('man','woman','man'),array(10,20,21));
	$ar3=array_combine($ar2, $ar1);
	$tb="<table border=1 text_align="center"><tr><td>学号</td><td>姓名</td><td>性别</td><td>年龄</td></tr>";
	for($i=0;$i<count($ar3[0]);$i++)
	{
		$tb.="<tr>";
		$tb.="<td>".$ar3[0][$i]."</td>";
		$tb.="<td>".$ar3[1][$i]."</td>";
		$tb.="<td>".$ar3[2][$i]."</td>";
		$tb.="<td>".$ar3[3][$i]."</td></tr>";
	}
	$tb.="</table>";
	echo "$tb";
?>
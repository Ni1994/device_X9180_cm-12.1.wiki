如果是Ubuntu16.04在编译内核的时候会报错。注释掉kernel/ZTE/X9180/kernel/timeconst.pl <br>
	if (!defined(@val)) {<br>
		@val = compute_values($hz);<br>
	}
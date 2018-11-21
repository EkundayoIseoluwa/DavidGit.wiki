This function compares two numbers.
<pre class="cpp" style="font-family:monospace;"><span style="color: #0000ff;">int</span> compareNum<span style="color: #008000;">&#40;</span><span style="color: #0000ff;">int</span> a, <span style="color: #0000ff;">int</span> b<span style="color: #008000;">&#41;</span><span style="color: #008000;">&#123;</span>
&nbsp;
	<span style="color: #0000ff;">if</span> <span style="color: #008000;">&#40;</span>a <span style="color: #000080;">&gt;</span> b<span style="color: #008000;">&#41;</span> <span style="color: #0000ff;">return</span> a<span style="color: #008080;">;</span>
&nbsp;
	<span style="color: #0000ff;">if</span><span style="color: #008000;">&#40;</span>b <span style="color: #000080;">&gt;</span> a<span style="color: #008000;">&#41;</span> <span style="color: #0000ff;">return</span> b<span style="color: #008080;">;</span>
&nbsp;
	<span style="color: #0000ff;">if</span><span style="color: #008000;">&#40;</span>a<span style="color: #000080;">==</span>b<span style="color: #008000;">&#41;</span> <span style="color: #0000ff;">return</span> <span style="color: #0000dd;">0</span><span style="color: #008080;">;</span>
&nbsp;
<span style="color: #008000;">&#125;</span></pre>
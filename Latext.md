# 数学公式篇
[常用数学公式表示方法](http://www.mohu.org/info/symbols/symbols.htm)
# 排版篇
## 表格与图片
1. 子图排版
用到subfig package 的 \subfigure  
```
\usepackage{subfig} %写在文件开头  
\begin{figure}  
\centering  
\subfigure[name of first subfigure]{\includegraphics[width=0.5\textwidth]{link to figure}} % you can use // here to change line  
\subfigure[name of another subfigure]{\includegraphics[width=0.5\textwidth]{link to figure}}  
\caption{\labele{name you used to for cross ref} things you want to explain under the graphic.}  
\end{figure}  
```
2. 跨栏显示图片或者表格
```
\begin{figure*}  
\end{figure*}
\begin{figure*}  
\end{figure*}  
```
3. 三线图
```
\usepackage{booktabs}    
\begin{table}  
\begin{tabular}{ccccc}  
\toprule % 最上面的粗线  
\midrule % 中间普通分割线  
\bottomrule % 最下面的粗线  
```
4. 表格变形
合并行是\multirow{合并多少行}{*居中显示}{内容}, 合并列是\multicolumn{合并多少列}{|c|两边分割线，居中显示}{内容}, 合并行同时合并列，在{内容}中嵌套
```
\usepackage{multirow}
\usepackage{multicolumn} 
\begin{table}
\centering
\small  % 缩小字体
\begin{tabular}{4}
\multicolum{2}{c}{\multirow{3}{*}{content}} & content & content \\  
\cline{3-4}  % 3-4列之间画分割线  
& content & content \\    
& content & content \\    
\hline  %分割线  
content & content & content & content\\  
\end{tabular}  
\caption{\label{table}content content content}  
\end{table}
```

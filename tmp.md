* 제1목적: 코드를 이해하기 쉬워야

<pre>
a_list 퀵정렬해 <b>란</b>:
    a_list := a_list 퀵정렬_따로해
    a_list <b>갖고</b> <b>나가</b>

a_list 퀵정렬_따로해 <b>란</b>:
    a_list 정렬됐다 <b>면</b> a_list <b>갖고</b> <b>나가</b>
    pivot := a_list[0]
    a := a_list[1...]  <i># ???</i>
    left := [a <b>각각의</b> x <b>마다</b> x &lt;= pivot <b>이면</b> x <b>써</b>]  <i># 면 == 이면</i>
    right := [a <b>각각의</b> x <b>마다</b> x &gt; pivot <b>이면</b> x <b>써</b>]
    (left 퀵정렬_따로해) + [pivot] + (right 퀵정렬_따로해) <b>갖고</b> <b>나가</b>

a_list 정렬됐다 <b>란</b>:
    1...(a_list 길이-1) <b>각각의</b> i <b>마다</b>:
        a_list[i - 1] &gt; a_list[i] <b>면</b>:
            <b>False</b> <b>갖고</b> <b>나가</b>
    <b>True</b> <b>갖고</b> <b>나가</b>

my_list := [3, 1, 4, 1, 5, 9]
my_list 퀵정렬해
my_list <b>출력해</b>
</pre>
Doolitlle:

$$ \begin{pmatrix}
    1 &0  &0 \\ 
    l_{21} &1  &0 \\ 
    1_{31}& l_{32} &1 
    \end{pmatrix} \begin{pmatrix}
        U_{11} &U_{12}  &U_{13} \\ 
        0 &U_{22}  &U_{23} \\ 
        0& 0 &U_{33} 
        \end{pmatrix} =
        \begin{pmatrix}
            a_{11} &a_{12}  &a_{13} \\ 
            a_{21} &a_{22}  &a_{23} \\ 
            a_{31}& a_{32} &a_{33} 
            \end{pmatrix} $$

En donde $$U_{11} = a_{11} , U_{12} = a_{12} , U_{13}= a_{13} $$
y
$$L_{21} U_{11}= a_{21} \rightarrow 
l_{21}=\frac{a_{21}}{U11} \rightarrow 
l_{31} U_{11}= a_{31}$$

### Codigo de matlab visto en clase:

```
Matlab matrices

A=[10-1 2 0; -1 11 -1 3; 2 -1 10 -1; 0 3 -1 8];
B=[6;25;-11;15]
x1=inv(A)*b;

x0[0000];
x2[0000];
e=100;
k=0;
TOL= 

While(abs(e>TOL))
for i=1:3
x2[1]=(b(1)-(A)(1,2)*x0(2)-A(1,3)*x0(3)-A(1,4)*x0(4))/A(1,1);
x2[2]=(b(2)-(A)(2,1)*x0(1)-A(2,3)*x0(3)-A(2,4)*x0(4))/A(2,2);
x2[3]=(b(3)-(A)(3,1)*x0(1)-A(3,2)*x0(2)-A(3,4)*x0(4))/A(3,3);
x2[4]=(b(4)-(A)(4,1)*x0(1)-A(4,3)*x0(3)-A(4,2)*x0(4))/A(4,4);

x0+x2;

k=k+1;

end
```











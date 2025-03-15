# USO DE FORK

Función que crea un proceso, el cual será una réplica de su padre.
''' int pid = fork(); '''

pid = 0 <-- proceso hijo , pid>0 <-- proceso padre, pid =-1 <--error

https://man7.org/linux/man-pages/man2/fork.2.html

    #include <unistd.h>
    #include <stdio.h>
    #include <stdlib.h>

    int main(int argc,char **argv)
    {
      pid_t f = fork();
      if(f == 0)
      {
        printf("Proceso Hijo.\n");
      }
      else if(f > 0)
      {
        printf("Proceso Pdre.\n");
      }
      else
      {
        printf("Error.\n");
      }
    }

Ejemplos de ejecuciones :

![image](https://github.com/user-attachments/assets/79409789-0111-49b2-aaf2-c41cc5933fcd)
![image](https://github.com/user-attachments/assets/e64389b0-bc6b-4612-9781-d6bf8d3577c9)

## Impresión del pid de un proceso y el pid de su padre :
   
getpid, getppid - get process identification

https://man7.org/linux/man-pages/man2/getpid.2.html

![image](https://github.com/user-attachments/assets/8dbf4ffd-95a9-476b-b957-327620a99275)
![image](https://github.com/user-attachments/assets/a20aae17-5b35-495c-9175-a475c7e84c6d)

### ¿ Como funciona ?

Esquema de como es el esquema de procesos anteriormente ejecutado.
El padre del primer proceso creado es la misma terminal bash.

![Sin título](https://github.com/user-attachments/assets/5d5fd020-96e0-4855-a6e3-20bd9c455400)


## USO DE FORK VAIRAS VECES 

Cuando usamos la función fork varias veces el esquema de nuestro programa cambia drásticamente .
Por ello se pueden dar árboles de procesos , para ello vamos a ver como se generan dependiendo de como usemos el fork().

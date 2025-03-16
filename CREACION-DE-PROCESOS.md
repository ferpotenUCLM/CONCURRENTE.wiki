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

    #include <unistd.h>
    #include <stdio.h>
    #include <stdlib.h>
    #include <stdbool.h>

    int main(int argc,char **argv)
    {
      pid_t pid;
      pid = fork();

      if(pid == 0)
      {
        sleep(5);
        printf("Proceso Hijo %d cuyo padre es %d. \n",getpid(),getppid());
        while(true);
      }
      else if(pid > 0)
      {
        sleep(1);
        printf("Proceso Padre PID %d cuyo padre es %d. \n",getpid(),getppid());
        while(true);
      }
      else
      {
        printf("Error.\n");
      }
    }

### ¿ Como funciona ?

Esquema de como es el esquema de procesos anteriormente ejecutado.
El padre del primer proceso creado es la misma terminal bash.

![Sin título](https://github.com/user-attachments/assets/5d5fd020-96e0-4855-a6e3-20bd9c455400)


## USO DE FORK VAIRAS VECES 

Cuando usamos la función fork varias veces el esquema de nuestro programa cambia exponencialemte 2^n.
Por ello se pueden dar árboles de procesos , para ello vamos a ver como se generan dependiendo de como usemos el fork().

![image](https://github.com/user-attachments/assets/f201b80f-8d65-4a26-baba-5bf97b49b93c)

![image](https://github.com/user-attachments/assets/78dbe960-3d38-4bbb-8473-09ec75456e27)

En este caso se producen 2^3 procesos. El esquema de procesos será el siguiente : 

![Sin título](https://github.com/user-attachments/assets/ceb2cd3d-9086-47f4-a284-65c65cb62dfc)

### Ahora por ejemplo intentaremos seguir crear un árbol 2^n veces :   

![image](https://github.com/user-attachments/assets/c47b97a3-318b-4e66-9c06-6716b2ac51e5)
![image](https://github.com/user-attachments/assets/c4f2d2fc-815e-49ea-b230-e534bb79380a)

### Como crear un árbol de procesos lineal : (uno detrás de otro , solo forkea el último hijo)
Para esto tenemos que evitar que el proceso padre siga creando procesos , es decir limitarlo de alguna manera .

    #include <unistd.h>
    #include <stdio.h>
    #include <stdlib.h>
    #include <stdbool.h>

    int main(int argc,char **argv)
    {
      int i,n;
      printf("Introduce n veces que vamos a realizar fork para crear 2^n procesos :\n");
      scanf("%d", &n);
      for(i=0;i<n;i++)
      {
        if(fork() != 0) break; //si no eres el hijo no hagas fork (break interrumpe el ciclo fork)
      }
      printf("Proceso %d cuyo padre es %d. \n",getpid(),getppid());
      sleep(1);

    }


![image](https://github.com/user-attachments/assets/b76a6a8f-71fe-4f49-9f9a-c976a752ce6c)

#### Y si ahora queremos que los procesos solo los cree el primer proceso padre : 

![image](https://github.com/user-attachments/assets/4405529a-14ac-49e2-86ca-7256ac212a84)
![image](https://github.com/user-attachments/assets/33e06914-96a2-49b4-8633-c39f28ca2ac3)

### Como creamos un árbol de procesos dirigido : 

![image](https://github.com/user-attachments/assets/2704605d-afee-48c2-ac17-beebabb715ac)


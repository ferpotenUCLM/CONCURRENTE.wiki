# USO DE FORK Y EXECV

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
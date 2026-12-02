# foxhound-patch355-test
A correção trata de como o Foxhound traduz certos shaders para a placa AMD.  Alguns shaders consultam o tamanho de um buffer e também leem dados dele.  O registro apontava uma violação de acesso (0xc0000005) dentro do driver AMD amdxc64.dll, no endereço +0x861b9f. Não havia um nome mais específico para o erro

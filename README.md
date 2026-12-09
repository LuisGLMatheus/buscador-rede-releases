# Buscador da Rede — instaladores

Distribuição oficial para Windows 64 bits. Este repositório não contém o código-fonte do aplicativo.

## Instalar

Baixe o arquivo `.exe` na [versão mais recente](https://github.com/LuisGLMatheus/buscador-rede-releases/releases/latest).

Quem usa a versão 1.1.3 ou anterior precisa instalar a versão 1.2.0 ou posterior uma vez. A partir daí, o aplicativo verifica novas versões ao iniciar e a cada quatro horas, baixa a atualização e avisa quando estiver pronta para instalar. Também é possível usar **Configurações → Atualizações → Verificar agora**.

O programa verifica assinatura Ed25519, versão e SHA-512 antes de instalar. O instalador não possui certificado Authenticode; o Windows pode exibir aviso de editor desconhecido. Não é necessário instalar Node.js.

Endereço de atualização usado pelo aplicativo:

`https://github.com/LuisGLMatheus/buscador-rede-releases/releases/latest/download`

A rotina semanal renova somente o prazo do manifesto da versão atual. Ela não altera instaladores nem publica versões novas. A chave privada permanece em GitHub Actions Secrets.

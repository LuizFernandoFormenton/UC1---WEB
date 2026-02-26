# Como instalar e rodar o React
É necessárioter instalado o **Node** no computador.

Em seguida, abrir o terminal (CMD) na pasta onde vai ficar o projeto d e digitar o comando ```npx create-next-pp```.
*Nota: Estamos usando o react junto do **NextJS***
Escolher as seguintes opções na instalação:
- No, Customize settings
- Use TypeScript? Escolher a opção **No**
- Use Tailwind CSS? Escolher a opção **No**
- O restante das opções pode deixar o padrão.

Depois de baixado, se quiser, faça a limpeza dos arqvuios padrão que vem no projeto (Arquivos de CSS, SVG, ico.)

Por fim, para **iniciar** (rodar) um projeto em React, rodar no terminal o comando ```npm run dev```.
*Nota: Tenha certeza de rodar essecomando na pasta raiz do projeto*

## Como criar um módulo/comoponete em React
Sempre que for criar um móudlo ou um componente use essa estrutura:
```
export default function Produtos() {
    return (

        <div>

        </div>

    )

}

```
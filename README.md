# Jurídico: skills e vistoria

Repositório do departamento jurídico com skills do Claude em **arquivos só de texto**.

## Conteúdo

| Pasta | O que é |
| --- | --- |
| `skills/vistoria-de-repositorio-skills` | Skill que faz a vistoria de segurança de skills, plugins e conectores de terceiros antes de baixar. Lê só texto. |
| `PROMPT-INSTALACAO.md` | Prompt para preparar a instalação do pacote jurídico aprovado. |

## Como instalar a skill

1. Abra a página de **Releases** deste repositório e baixe o `.zip` da versão mais recente.
2. Confira o `sha256` informado no texto da versão.
3. No Claude, vá em Configurações, Capacidades, Skills e envie o `.zip`.
   Se a sua organização usa a biblioteca de skills, peça ao administrador para publicá-la.

## Regras do repositório

- Só arquivos de texto (`.md`, `LICENSE`). Nada de scripts, binários ou arquivos compactados dentro das pastas das skills.
- Toda mudança passa por pull request e volta para a vistoria antes de uma nova versão.
- A vistoria é uma triagem para o administrador e o TI. Não é um laudo de segurança.

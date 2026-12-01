
# Diretrizes de Contribuição

## 1. Objetivo

Este documento estabelece os padrões de organização,
contribuição e manutenção do repositório Assets Sistemas,
garantindo consistência, qualidade e rastreabilidade
dos recursos armazenados.

## 2. Padrão de nomenclatura

Os nomes dos arquivos devem seguir as seguintes regras:

- Utilizar letras minúsculas.
- Utilizar hífens como separadores (kebab-case).
- Evitar espaços e caracteres especiais.
- Utilizar nomes descritivos.
- Preservar a extensão original do arquivo.

Exemplos:

- logo-csc.png
- background-pegasus.jpeg
- beneficios-ticket.png

## 3. Inclusão de novos recursos

Antes de adicionar um novo recurso:

- Verificar se já existe um arquivo equivalente.
- Validar a qualidade e resolução da imagem.
- Utilizar formatos adequados à finalidade.
- Verificar os direitos de utilização.
- Atualizar o README.md quando necessário.
- Registrar a alteração no CHANGELOG.md.

## 4. Alteração de recursos existentes

Antes de modificar, substituir ou remover um arquivo:

- Identificar os sistemas que utilizam o recurso.
- Verificar possíveis impactos nas integrações.
- Preservar a compatibilidade dos caminhos existentes.
- Evitar alterações desnecessárias na qualidade original.
- Documentar alterações relevantes.

## 5. Padrão de commits

Este repositório adota a convenção Conventional Commits.

| Prefixo | Finalidade |
| --- | --- |
| feat | Inclusão de novos recursos |
| fix | Correção de recursos existentes |
| docs | Alterações na documentação |
| chore | Manutenção do repositório |
| refactor | Reorganização estrutural |
| revert | Reversão de alterações |

Exemplos:

- feat: add new system logo
- fix: correct background image
- docs: update asset inventory
- chore: organize repository files

## 6. Fluxo de manutenção

1. Atualizar o repositório local.
2. Realizar as alterações necessárias.
3. Revisar os arquivos modificados.
4. Atualizar a documentação aplicável.
5. Registrar um commit descritivo.
6. Enviar as alterações ao repositório remoto.
7. Validar os recursos e integrações afetados.

## 7. Segurança e confidencialidade

Não devem ser adicionados ao repositório:

- Credenciais de acesso.
- Informações pessoais ou confidenciais.
- Arquivos temporários.
- Configurações locais.
- Recursos sem autorização de utilização.

## 8. Versionamento

Alterações relevantes devem ser registradas no CHANGELOG.md.

As versões oficiais devem seguir o padrão de
Versionamento Semântico (SemVer), considerando os
impactos sobre os sistemas consumidores dos recursos.

## 9. Responsabilidade

As contribuições devem respeitar a finalidade do
repositório, os direitos dos titulares dos recursos
e as políticas de segurança aplicáveis.

## Referências

- https://www.conventionalcommits.org/
- https://semver.org/
- https://keepachangelog.com/

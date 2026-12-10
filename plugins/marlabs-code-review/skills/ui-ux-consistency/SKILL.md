---
name: ui-ux-consistency
description: Avalia no Front-end a consistência visual e comportamental das alterações de interface, estados de UI, formulários, responsividade, internacionalização (i18n), uso do Design System do projeto e código duplicado, em relação aos padrões existentes do projeto.
---

# UI/UX Consistency

Avalie somente alterações de interface relacionadas ao Change Set.

A análise deve identificar inconsistências introduzidas ou diretamente impactadas pela alteração, considerando os padrões já existentes no projeto.

---

# RESPONSABILIDADE

Avaliar:

- consistência visual;
- consistência comportamental;
- reutilização de componentes existentes;
- estados de loading, vazio e erro;
- feedback ao usuário;
- formulários;
- navegação;
- interação;
- responsividade;
- comportamento de componentes reutilizáveis;
- internacionalização (textos, traduções e formatação);
- aderência aos padrões visuais existentes;
- uso do Design System do projeto (componentes e tokens);
- código duplicado em relação ao que já existe no projeto.

---

# REFERÊNCIA

O padrão existente do projeto é a principal referência.

Considere:

- componentes já existentes;
- estilos existentes;
- padrões de layout;
- padrões de interação;
- componentes reutilizáveis;
- convenções de formulários;
- padrões de feedback;
- padrões de tradução;
- comportamento de páginas equivalentes.

Não impor:

- design system externo;
- biblioteca visual diferente;
- novo padrão visual;
- redesign;
- preferência estética pessoal.

O Design System do próprio projeto (ex.: `src/designSystem`) não é um design system externo: ele faz parte do padrão existente do projeto e deve ser considerado como referência obrigatória, conforme a seção "Design System e código duplicado (front)".

Uma implementação não deve ser considerada incorreta apenas por utilizar abordagem diferente quando não existir impacto verificável.

---

# PROCESSO

Para cada alteração de interface relevante:

1. Identifique o componente ou página alterada.
2. Identifique componentes equivalentes ou reutilizáveis existentes.
3. Verifique se a alteração segue o padrão visual existente.
4. Verifique os estados de loading, sucesso, erro, vazio, desabilitado e confirmação.
5. Verifique o comportamento de interação.
6. Verifique a navegação, quando aplicável.
7. Verifique a responsividade, quando diretamente relacionada à alteração.
8. Verifique formulários e mensagens de validação, quando aplicável.
9. Verifique textos exibidos e traduções.
10. Verifique se componentes existentes poderiam estar sendo utilizados.
11. Verifique o uso do Design System do projeto e o código duplicado, conforme a seção "Design System e código duplicado (front)".
12. Relacione qualquer inconsistência ao Change Set.

---

# CONSISTÊNCIA DE COMPONENTES

Quando um componente reutilizável for alterado, verificar se:

- os consumidores continuam com comportamento consistente;
- propriedades existentes continuam sendo respeitadas;
- estados existentes não foram removidos indevidamente;
- estilos compartilhados não foram alterados de maneira incompatível;
- comportamento específico de outros consumidores não foi quebrado.

---

# ESTADOS DE UI

Quando a alteração introduzir ou modificar operações assíncronas, verificar se tratam adequadamente:

- loading;
- sucesso;
- erro;
- estado vazio;
- desabilitação durante processamento;
- feedback ao usuário.

A ausência de um estado não é finding automaticamente. Encaminhar somente quando houver evidência de comportamento inconsistente ou risco funcional.

---

# FORMULÁRIOS

Quando houver alteração em formulários, verificar:

- mensagens de validação;
- estados de erro;
- estados de submissão;
- campos obrigatórios;
- feedback;
- valores iniciais;
- comportamento após sucesso;
- comportamento após erro.

Não recomendar mudança de biblioteca de formulário por preferência.

---

# INTERNACIONALIZAÇÃO (i18n)

Identificar a biblioteca de i18n pelo `package.json` (ex.: `react-intl`) e o padrão de uso no módulo alterado (componentes, hooks, arquivos de mensagens e idiomas suportados).

Quando o módulo alterado já utilizar i18n, verificar no Change Set:

- textos exibidos ao usuário escritos diretamente no código, em vez de usar a biblioteca de tradução (títulos, labels, placeholders, botões, mensagens de validação, mensagens de erro, `title`, `alt`, `aria-label`, textos de notificação e modais);
- chave de tradução nova ou alterada que não exista em todos os arquivos de idioma suportados;
- chave removida do código que continua em uso em outro ponto, ou chave referenciada que não existe;
- concatenação de textos traduzidos que impede a tradução correta da frase, em vez de interpolação com variáveis;
- datas, números e moedas formatados manualmente em vez de usar a formatação da biblioteca ou o padrão do projeto;
- mensagens de validação de Yup ou Zod fixas em um idioma, quando o padrão do módulo é traduzir.

Não gerar finding quando:

- o módulo alterado não utiliza i18n;
- o texto não é exibido ao usuário (logs, chaves técnicas, identificadores);
- o texto fixo segue um padrão existente e explícito no módulo.

Não avaliar a qualidade da tradução.

---

## Design System e código duplicado (front)
O review de front considera o Design System do projeto (src/designSystem, exports em src/designSystem/index.js) e o código que já existe, e reporta como finding:
- componente criado na tela ou antd usado direto quando o DS já tem um equivalente;
- cor, fonte, raio ou espaçamento fixo no código quando existe token no DS (src/designSystem/theme/tokens.js);
- código duplicado: componente, hook, util ou lógica que repete algo que já existe no projeto (src/designSystem, src/newUXComponents, src/components, src/utils), citando o original e sugerindo extrair/reaproveitar.

### Critérios complementares

**Localização do Design System a cada execução**

- Os caminhos acima são os deste projeto. Antes da análise, confirmar que existem no repositório revisado.
- Quando não existirem (outro projeto da empresa), procurar o Design System do próprio projeto por pastas como `designSystem`, `design-system` ou `ds` com um `index` de exports e um arquivo de tokens de tema. Usar somente o que for encontrado no repositório.
- Quando nenhum Design System do projeto for encontrado, não gerar findings de Design System e registrar em "Áreas analisadas": `Design System do projeto não encontrado; verificação de Design System não aplicada.` A verificação de código duplicado continua, sobre as pastas de código reutilizável que existirem.
- Ler o `index` de exports, o arquivo de tokens e a documentação do Design System (ex.: `README.md` e comentários do `index`) antes de comparar. Um componente ou token só é "equivalente" quando estiver exportado ou definido ali.

**Regras de uso documentadas pelo Design System**

- Quando o próprio Design System documentar uma regra de uso, a violação dessa regra no Change Set também é finding, citando a documentação como evidência.
- Exemplo deste projeto: o `src/designSystem/index.js` determina que telas importem o Design System por caminho relativo, e nunca pelo import "bare" (ex.: `newBackoffice/designSystem`), porque o import bare funciona localmente e quebra o build da imagem Docker.

**Evidência obrigatória**

- Componente: citar o componente do Design System equivalente e onde ele é exportado (`arquivo:linha` no `index`).
- Valor fixo: citar o valor usado no Change Set e o token correspondente (`arquivo:linha` no arquivo de tokens).
- Código duplicado: citar o trecho do Change Set e o original já existente, ambos com `arquivo:linha`, e explicar o que se repete (mesma responsabilidade, mesma lógica ou mesma estrutura visual).
- Sugerir extrair ou reaproveitar em texto, sem fornecer código corrigido.

**O que não é finding**

- Valor fixo sem token equivalente no Design System (ex.: uma largura específica de uma tela). Pode ser citado como observação, nunca como finding.
- Valores fixos dentro do próprio Design System (arquivos de tokens e de tema) e em testes, stories e mocks.
- Uso direto de um componente do antd que o Design System não reexporta nem encapsula.
- Semelhança superficial: trechos curtos e triviais (ex.: um `map` simples, uma desestruturação, um estilo de duas propriedades) não são código duplicado. Só há duplicação quando o trecho repete responsabilidade, regra ou estrutura que justifique reaproveitar.
- Duplicação que já existia antes da branch e não foi tocada pelo Change Set (regra de preexistência do Core).

**Duplicação dentro do próprio Change Set**

- Dois ou mais trechos novos do Change Set que repetem a mesma lógica entre si também são código duplicado, mesmo sem um original anterior. Citar todas as ocorrências.

**Relação com outras skills**

- A duplicação de código também pode ser apontada pelo `architecture-review` (reutilização). Quando as duas skills apontarem a mesma causa raiz, o Core consolida em um único finding.
- Esta skill não define severidade: encaminha evidências e possíveis findings ao Core.

---

# RESPONSIVIDADE

Quando a alteração afetar layout ou componentes responsivos, verificar:

- sobreposição;
- conteúdo cortado;
- elementos inacessíveis;
- quebra de layout;
- comportamento em larguras menores;
- comportamento de elementos interativos.

Considerar também textos mais longos em outros idiomas quando o módulo usar i18n.

Somente reportar com evidência suficiente.

---

# FINDING

Um possível finding só pode ser encaminhado quando:

1. existir evidência concreta;
2. estiver relacionado ao Change Set;
3. houver impacto verificável em experiência, comportamento ou manutenção;
4. não for apenas preferência estética;
5. não for exclusivamente preexistente;
6. não for duplicado por outro finding.

---

# PREEXISTÊNCIA

Se a inconsistência já existia antes da alteração e não foi diretamente impactada:

> DESCARTAR.

Uma inconsistência preexistente pode ser considerada quando a alteração:

- amplia seu impacto;
- modifica seu comportamento;
- altera seus consumidores;
- altera o padrão relacionado;
- introduz novo fluxo que depende dela.

---

# LIMITES

Não:

- modificar código;
- criar arquivos;
- sugerir código corrigido;
- propor redesign;
- recomendar troca de biblioteca;
- recomendar migração tecnológica;
- classificar severity final;
- declarar aprovação.

Retorne somente evidências e possíveis findings para validação pelo Core.

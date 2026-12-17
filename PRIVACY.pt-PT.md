# Política de Privacidade do EventCap

Esta política é uma tradução da versão em chinês. Em caso de divergência, prevalece a versão em chinês.

Última atualização: 16 de dezembro de 2026

Data de entrada em vigor: 16 de dezembro de 2026

**Resumo:** o EventCap não nos envia qualquer informação. Não operamos nenhum servidor para o EventCap, e não há conta, estatísticas de utilização nem comunicação de falhas. O EventCap só capta som depois de o iniciar. A voz dos oradores e o seu glossário são enviados diretamente do computador do local do evento para a sua própria conta Alibaba Cloud Model Studio; todas as restantes informações ficam no computador. O nosso site contabiliza as visitas, sem cookies (consulte a secção 6).

## 1. Quem somos

O EventCap é disponibilizado por Seacen Zhao, programador individual («nós»). Esta política abrange a aplicação EventCap, a ferramenta de linha de comandos `eventcap` e a skill de agente que a acompanha (em conjunto, «EventCap»), em Mac e Windows, bem como o site eventcap.seacen.dev.

## 2. Informações guardadas no seu computador

O EventCap guarda na sua pasta de dados (`~/Library/Application Support/EventCap/data/` no Mac, `%APPDATA%\EventCap\data\` no Windows): uma gravação de cada sessão (pode desativar a gravação antes de começar); registos de legendas (texto original, traduções, tempos, estado das ligações e consumo); glossários, que podem incluir nomes de pessoas e os nomes dos colegas que confirmaram traduções; ficheiros de marca, logótipos e tipos de letra; definições; e o endereço do seu espaço de trabalho.

A sua chave de API é cifrada pelo sistema operativo (Porta-chaves no Mac, DPAPI no Windows), e nem a linha de comandos nem os agentes a conseguem ler. As gravações e os registos não são cifrados separadamente; por isso, defina uma palavra-passe no computador.

## 3. Informações enviadas ao Model Studio

Enquanto as legendas estão a decorrer, o EventCap envia o áudio e o glossário através de ligações cifradas, diretamente do computador do local do evento para o espaço de trabalho do Model Studio que indicou com a sua chave de API, e recebe o texto original e as traduções. O EventCap só aceita endereços do Model Studio. Liga-se também uma vez quando guarda uma chave de API, para a verificar, e volta a enviar a gravação de uma sessão quando traduz essa sessão outra vez. O EventCap não se liga a mais nada.

O Model Studio trata estas informações nos termos do acordo celebrado entre si e a Alibaba Cloud e da política de privacidade da Alibaba Cloud, e o consumo é faturado na sua conta Model Studio. Não recebemos estas informações nem temos acesso a elas. O serviço de tradução funciona na região do seu espaço de trabalho (por exemplo, a região de Pequim, na China continental); se o computador do local do evento estiver noutro país ou região, o áudio e o glossário são transferidos para fora desse país ou região.

## 4. Oradores e público

**Antes do evento, informe os oradores de que a sua intervenção será gravada, traduzida na nuvem e apresentada nos ecrãs do local do evento, e obtenha os consentimentos exigidos no local onde se encontra** (consulte a secção 5 dos [Termos de Utilização](./TERMS.pt-PT.md)).

O EventCap utiliza apenas o som de um microfone ou de uma interface de áudio, nunca a câmara. Para captar o som reproduzido por um Mac, o macOS pede a permissão Gravação do ecrã e de áudio do sistema; o EventCap utiliza-a apenas para o som e não grava o ecrã.

## 5. Outros terceiros

- **Microsoft Store:** a versão para Windows é instalada, atualizada e licenciada através da Microsoft Store, nos termos da declaração de privacidade da Microsoft.
- **GitHub:** quando transfere o EventCap a partir do GitHub ou do nosso site, o GitHub pode registar o seu endereço IP, nos termos da respetiva declaração de privacidade.
- **Agentes:** o EventCap coloca a sua skill nas pastas de skills dos agentes instalados no computador (como o Claude Code ou o Codex). Quando utiliza o EventCap através de um agente, este pode ler e alterar os seus glossários, ficheiros de marca e registos de sessões, e pode enviá-los para o serviço de modelos que utiliza, nos termos do respetivo fornecedor.

## 6. Informações que recebemos

Só recebemos informações quando:

- **Nos envia um e-mail:** recebemos o seu endereço de e-mail e a sua mensagem, e utilizamo-los apenas para responder.
- **Visita o nosso site:** para perceber como o site é utilizado, contabilizamos as visitas no nosso próprio servidor. Registamos as páginas que visita, o site a partir do qual chegou, os botões de transferência em que clica, bem como o seu navegador, dispositivo, idioma e localização aproximada. As estatísticas de visitas não utilizam cookies nem guardam o seu endereço IP, e os navegadores que enviam o sinal Do Not Track (não rastrear) não são contabilizados. O site só guarda um cookie quando muda de idioma, para memorizar a sua escolha; esse cookie não é utilizado para as estatísticas.

Se estiver sujeito à legislação de proteção de dados da União Europeia ou do Reino Unido (RGPD), os nossos fundamentos jurídicos são os seguintes: a resposta ao seu e-mail é necessária para dar seguimento ao seu pedido e assenta no nosso interesse legítimo em responder aos utilizadores; a utilização breve do seu endereço IP enquanto o site transmite uma página, bem como a conservação do cookie de idioma, assentam no nosso interesse legítimo em fazer funcionar o site e memorizar o idioma que escolheu; a contabilização das visitas assenta no nosso interesse legítimo em perceber como o site é utilizado.

Não vendemos, alugamos nem partilhamos as suas informações com ninguém.

## 7. Conservação e eliminação

As gravações, os registos de legendas (que podem incluir nomes reais) e os glossários ficam no seu computador até os eliminar; o EventCap nunca elimina nada por si. Quando elimina uma sessão no EventCap, a respetiva gravação e os registos de legendas são eliminados em conjunto e não podem ser recuperados. Remover a aplicação EventCap não elimina a pasta de dados nem a chave de API guardada; para remover tudo, consulte [Remover o EventCap e os seus dados](https://eventcap.seacen.dev/docs/uninstall/). As informações já enviadas para o Model Studio regem-se pelas políticas da Alibaba Cloud. As estatísticas de visitas do site são guardadas no nosso servidor durante 25 meses.

## 8. Os seus direitos

As suas informações no EventCap estão no seu computador e pode consultá-las, copiá-las, alterá-las e eliminá-las a qualquer momento. Relativamente aos e-mails que nos enviar, pode pedir o acesso, a retificação ou o apagamento, e responderemos no prazo de 15 dias úteis. Se estiver sujeito à legislação de proteção de dados da União Europeia ou do Reino Unido, tem ainda o direito de solicitar a limitação do tratamento das suas informações ou de se opor a esse tratamento, de as receber num formato de uso corrente e de apresentar reclamação junto da autoridade de proteção de dados do local onde reside.

## 9. Menores

O EventCap destina-se a organizações que realizam eventos e não se destina a crianças com menos de 14 anos.

## 10. Alterações a esta política

Publicaremos as versões atualizadas no nosso site, com as respetivas datas, e publicaremos as alterações significativas com, pelo menos, sete dias de antecedência relativamente à sua entrada em vigor. Antes de o EventCap enviar informações para um novo destino, indicá-lo-emos nesta política. Não reduziremos os direitos que lhe assistem ao abrigo desta política sem o seu consentimento expresso.

## 11. Contacte-nos

- Correio eletrónico: mail@seacen.dev
- Site: [eventcap.seacen.dev](https://eventcap.seacen.dev)

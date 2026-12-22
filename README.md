# nurseclick
Nurseclick — uma comunidade de educação em enfermagem, com conteúdos científicos, resumos de artigos, vídeos educativos e materiais de apoio para estudantes e profissionais de saúde.

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#641f35">
<meta name="description" content="Nurseclick: conhecimento, ciência e aprendizado para estudantes e profissionais de enfermagem.">
<title>Nurseclick | Conhecimento que cuida</title>
<style>
:root{
  --wine:#641f35;
  --wine2:#812e49;
  --rose:#ead4d8;
  --cream:#faf7f2;
  --ink:#34252a;
  --muted:#786970;
  --white:#fff;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  background:var(--cream);
  color:var(--ink);
  font-family:Arial,sans-serif;
  line-height:1.7;
}
header{
  background:var(--wine);
  color:white;
  padding:24px 7%;
}
.top{
  display:flex;
  justify-content:space-between;
  align-items:center;
  flex-wrap:wrap;
  gap:15px;
}
.logo{
  font-family:Georgia,serif;
  font-size:32px;
  font-weight:bold;
}
.logo span{color:#e8b9c6}
nav{display:flex;flex-wrap:wrap;gap:15px}
nav a{
  color:white;
  text-decoration:none;
  font-size:13px;
}
nav a:hover{color:#e8b9c6}
.hero{
  padding:75px 8%;
  background:linear-gradient(120deg,#641f35,#873d56);
  color:white;
}
.hero h1{
  font-family:Georgia,serif;
  font-size:clamp(35px,6vw,58px);
  line-height:1.15;
  max-width:750px;
  margin:0 0 18px;
}
.hero p{max-width:650px;color:#f4e7ea}
.tag{
  text-transform:uppercase;
  letter-spacing:3px;
  font-size:11px;
  color:#efc5d0;
}
.container{max-width:1100px;margin:auto;padding:45px 6%}
.section-title{
  font-family:Georgia,serif;
  color:var(--wine);
  font-size:30px;
  margin-bottom:8px;
}
.intro{color:var(--muted);margin-top:0}
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
  gap:17px;
  margin-top:25px;
}
.card{
  background:white;
  border:1px solid #eadfe1;
  border-radius:13px;
  padding:22px;
  box-shadow:0 4px 15px #4a1c2910;
}
.card h3{
  color:var(--wine);
  font-family:Georgia,serif;
  margin-top:0;
}
.card p{font-size:14px;color:#65575d}
.card a,.button{
  display:inline-block;
  color:var(--wine);
  font-weight:bold;
  font-size:13px;
  text-decoration:none;
  margin-top:8px;
}
.article{
  background:white;
  border-left:4px solid var(--wine2);
  padding:22px;
  margin:18px 0;
  border-radius:5px;
}
.article h3{color:var(--wine);margin-top:0}
.article p{margin-bottom:8px}
.note{
  background:#f1e5e7;
  padding:16px;
  border-radius:9px;
  font-size:14px;
}
.search{
  width:100%;
  padding:14px;
  border:1px solid #d9c6cc;
  border-radius:9px;
  font-size:15px;
  margin:15px 0;
  background:white;
}
details{
  background:white;
  padding:17px;
  border-radius:9px;
  margin:12px 0;
  border:1px solid #eadfe1;
}
summary{cursor:pointer;color:var(--wine);font-weight:bold}
footer{
  background:#3d1726;
  color:#f7e9ed;
  padding:35px 7%;
  text-align:center;
  font-size:13px;
}
footer a{color:#efc5d0}
.small{font-size:12px;color:var(--muted)}
hr{border:0;border-top:1px solid #eadfe1;margin:30px 0}
</style>
</head>
<body>

<header>
  <div class="top">
    <div class="logo">Nurse<span>click.</span></div>
    <nav>
      <a href="#inicio">Início</a>
      <a href="#biblioteca">Biblioteca</a>
      <a href="#anatomia">Anatomia</a>
      <a href="#farmacologia">Farmacologia</a>
      <a href="#sus">SUS</a>
      <a href="#videos">Vídeos</a>
      <a href="#estudos">Estudos</a>
    </nav>
  </div>
</header>

<section class="hero" id="inicio">
  <div class="tag">Educação • Ciência • Enfermagem</div>
  <h1>Conhecimento que cuida. Ciência que transforma.</h1>
  <p>
    Um espaço de aprendizado para quem escolheu cuidar.
    Explore conteúdos, revise conceitos, descubra pesquisas
    e fortaleça sua formação em enfermagem.
  </p>
</section>

<main>

<section class="container">
  <h2 class="section-title">Bem-vindo ao Nurseclick</h2>
  <p class="intro">
    Aprender enfermagem vai muito além de decorar técnicas.
    É compreender o paciente, reconhecer evidências científicas
    e desenvolver pensamento crítico.
  </p>
  <div class="grid">
    <div class="card">
      <h3>📚 Biblioteca</h3>
      <p>Conteúdos organizados para revisar disciplinas fundamentais.</p>
      <a href="#biblioteca">Explorar biblioteca →</a>
    </div>
    <div class="card">
      <h3>🔬 Ciência</h3>
      <p>Aprenda a interpretar pesquisas e encontrar evidências confiáveis.</p>
      <a href="#ciencia">Conhecer pesquisas →</a>
    </div>
    <div class="card">
      <h3>🩺 Prática</h3>
      <p>Reforce conhecimentos sobre segurança e assistência de enfermagem.</p>
      <a href="#pratica">Estudar conteúdos →</a>
    </div>
    <div class="card">
      <h3>🎓 Estudos</h3>
      <p>Questões de revisão e materiais para sua jornada acadêmica.</p>
      <a href="#estudos">Começar a estudar →</a>
    </div>
  </div>
</section>

<section class="container" id="biblioteca">
  <h2 class="section-title">Biblioteca de enfermagem</h2>
  <p class="intro">Conhecimentos essenciais para construir uma boa base profissional.</p>

  <input class="search" id="search" type="search"
  placeholder="Pesquisar um assunto..." oninput="filtrar()">

  <div class="grid" id="materiais">
    <div class="card material">
      <h3>Fundamentos de enfermagem</h3>
      <p>Conceitos fundamentais, assistência, cuidado humanizado e atribuições da equipe.</p>
      <a href="#fundamentos">Ler conteúdo →</a>
    </div>
    <div class="card material">
      <h3>Processo de Enfermagem</h3>
      <p>Entenda as etapas do Processo de Enfermagem e sua aplicação na assistência.</p>
      <a href="#processo">Ler conteúdo →</a>
    </div>
    <div class="card material">
      <h3>Segurança do paciente</h3>
      <p>Metas internacionais, prevenção de incidentes e cultura de segurança.</p>
      <a href="#seguranca">Ler conteúdo →</a>
    </div>
    <div class="card material">
      <h3>Anatomia e fisiologia</h3>
      <p>Conheça os sistemas do corpo humano e suas funções.</p>
      <a href="#anatomia">Ler conteúdo →</a>
    </div>
    <div class="card material">
      <h3>Farmacologia</h3>
      <p>Princípios de farmacologia, administração segura e cuidados.</p>
      <a href="#farmacologia">Ler conteúdo →</a>
    </div>
    <div class="card material">
      <h3>Saúde coletiva</h3>
      <p>SUS, Atenção Primária, vigilância em saúde e promoção da saúde.</p>
      <a href="#sus">Ler conteúdo →</a>
    </div>
  </div>
</section>

<section class="container" id="fundamentos">
  <h2 class="section-title">Fundamentos de enfermagem</h2>
  <p class="intro">A base para uma assistência segura, ética e humanizada.</p>

  <div class="article">
    <h3>O que é enfermagem?</h3>
    <p>
      A enfermagem é uma ciência e prática profissional dedicada ao cuidado
      de indivíduos, famílias e comunidades. Atua na promoção da saúde,
      prevenção de doenças, recuperação e reabilitação.
    </p>
    <p>
      O cuidado envolve conhecimento científico, habilidades técnicas,
      comunicação, ética e respeito à dignidade humana.
    </p>
  </div>

  <div class="article">
    <h3>O cuidado humanizado</h3>
    <p>
      A assistência humanizada considera o paciente em sua integralidade.
      Isso significa reconhecer suas necessidades físicas, emocionais,
      sociais e culturais.
    </p>
    <p>
      Escuta qualificada, acolhimento, respeito à autonomia e comunicação
      clara são elementos importantes desse cuidado.
    </p>
  </div>

  <div class="article">
    <h3>Sinais vitais</h3>
    <p>
      Os sinais vitais são parâmetros utilizados para acompanhar condições
      fisiológicas e identificar possíveis alterações clínicas.
    </p>
    <ul>
      <li>Temperatura corporal.</li>
      <li>Frequência cardíaca.</li>
      <li>Frequência respiratória.</li>
      <li>Pressão arterial.</li>
      <li>Saturação periférica de oxigênio.</li>
      <li>Dor, conforme avaliação e escala apropriada.</li>
    </ul>
    <p>
      A interpretação deve considerar idade, condições clínicas,
      contexto e protocolos institucionais.
    </p>
  </div>
</section>

<section class="container" id="processo">
  <h2 class="section-title">Processo de Enfermagem</h2>
  <p class="intro">Organização do cuidado com raciocínio clínico e método científico.</p>

  <div class="article">
    <h3>As cinco etapas</h3>
    <ol>
      <li><b>Avaliação de Enfermagem:</b> coleta de dados subjetivos e objetivos.</li>
      <li><b>Diagnóstico de Enfermagem:</b> identificação das necessidades e respostas humanas.</li>
      <li><b>Planejamento:</b> definição de resultados esperados e intervenções.</li>
      <li><b>Implementação:</b> execução das intervenções planejadas.</li>
      <li><b>Evolução de Enfermagem:</b> avaliação dos resultados alcançados e revisão do plano.</li>
    </ol>
    <p>
      O Processo de Enfermagem deve ser documentado e realizado de maneira
      sistemática, considerando as necessidades de cada pessoa.
    </p>
  </div>
  <div class="note">
    Atenção: o Processo de Enfermagem é regulamentado pelo Conselho Federal
    de Enfermagem. Consulte a Resolução COFEN nº 736/2024 e suas atualizações.
  </div>
</section>

<section class="container" id="seguranca">
  <h2 class="section-title">Segurança do paciente</h2>
  <p class="intro">Prevenir danos é parte essencial da qualidade assistencial.</p>

  <div class="grid">
    <div class="card">
      <h3>Identificação correta</h3>
      <p>Utilizar identificadores previstos no protocolo institucional antes de procedimentos e cuidados.</p>
    </div>
    <div class="card">
      <h3>Comunicação efetiva</h3>
      <p>Transmitir informações completas, claras e oportunas entre profissionais.</p>
    </div>
    <div class="card">
      <h3>Segurança medicamentosa</h3>
      <p>Seguir protocolos institucionais, conferir prescrições e registrar a assistência.</p>
    </div>
    <div class="card">
      <h3>Prevenção de infecções</h3>
      <p>Higienização das mãos e aplicação das precauções recomendadas.</p>
    </div>
    <div class="card">
      <h3>Prevenção de quedas</h3>
      <p>Avaliar riscos e implementar medidas preventivas individualizadas.</p>
    </div>
    <div class="card">
      <h3>Lesão por pressão</h3>
      <p>Avaliar a pele, mobilidade, nutrição e outros fatores de risco.</p>
    </div>
  </div>
</section>

<section class="container" id="pratica">
  <h2 class="section-title">Prática e procedimentos</h2>
  <p class="intro">Estude os fundamentos que orientam uma assistência responsável.</p>

  <div class="article">
    <h3>Curativos e cuidados com feridas</h3>
    <p>
      A avaliação de feridas considera localização, dimensões, tecido presente,
      exsudato, bordas, pele ao redor, sinais de infecção e condições clínicas
      da pessoa.
    </p>
    <p>
      A escolha da cobertura deve considerar a avaliação profissional,
      objetivos terapêuticos, características da lesão e protocolos aplicáveis.
    </p>
  </div>

  <div class="article">
    <h3>Higienização das mãos</h3>
    <p>
      É uma das principais medidas para prevenir a transmissão de
      microrganismos nos serviços de saúde. Deve ser realizada nos momentos
      recomendados pela Organização Mundial da Saúde.
    </p>
  </div>

  <div class="article">
    <h3>Registros de enfermagem</h3>
    <p>
      Os registros devem ser claros, objetivos, completos, cronológicos
      e realizados conforme as normas profissionais e institucionais.
      Devem refletir os cuidados efetivamente prestados.
    </p>
  </div>
</section>

<section class="container" id="anatomia">
  <h2 class="section-title">Anatomia e fisiologia</h2>
  <p class="intro">Uma visão introdutória dos principais sistemas do organismo.</p>

  <div class="article">
    <h3>Sistema cardiovascular</h3>
    <p>
      É formado pelo coração e vasos sanguíneos. Sua função principal é
      transportar sangue, oxigênio, nutrientes e outras substâncias pelo corpo.
    </p>
  </div>
  <div class="article">
    <h3>Sistema respiratório</h3>
    <p>
      Participa das trocas gasosas. O oxigênio é captado nos pulmões e o
      dióxido de carbono é eliminado durante a expiração.
    </p>
  </div>
  <div class="article">
    <h3>Sistema renal</h3>
    <p>
      Os rins participam da filtração do sangue, regulação do equilíbrio
      hidroeletrolítico e ácido-base, além de outras funções importantes.
    </p>
  </div>
  <div class="article">
    <h3>Sistema nervoso</h3>
    <p>
      Coordena funções corporais, percepção sensorial, movimentos,
      memória e respostas a estímulos.
    </p>
  </div>
</section>

<section class="container" id="farmacologia">
  <h2 class="section-title">Farmacologia</h2>
  <p class="intro">Princípios para compreender os medicamentos e a assistência segura.</p>

  <div class="article">
    <h3>Farmacocinética</h3>
    <p>
      Estuda o que o organismo faz com o medicamento. Inclui absorção,
      distribuição, metabolismo e excreção.
    </p>
  </div>
  <div class="article">
    <h3>Farmacodinâmica</h3>
    <p>
      Estuda os efeitos dos medicamentos no organismo e seus mecanismos
      de ação.
    </p>
  </div>
  <div class="article">
    <h3>Vias de administração</h3>
    <p>
      Existem diferentes vias de administração, como oral, sublingual,
      tópica, inalatória e parenteral. Cada uma apresenta características,
      indicações e cuidados próprios.
    </p>
  </div>
  <div class="note">
    Conteúdo educacional: medicamentos, doses, diluições e administração
    devem ser estudados e aplicados somente conforme prescrição,
    legislação, protocolos e supervisão profissional cabível.
  </div>
</section>

<section class="container" id="sus">
  <h2 class="section-title">SUS e saúde coletiva</h2>
  <p class="intro">Compreenda a organização do sistema público de saúde brasileiro.</p>

  <div class="article">
    <h3>Princípios doutrinários do SUS</h3>
    <ul>
      <li><b>Universalidade:</b> saúde como direito de todos.</li>
      <li><b>Integralidade:</b> cuidado que considera as diferentes necessidades de saúde.</li>
      <li><b>Equidade:</b> atenção às diferentes necessidades, buscando reduzir desigualdades.</li>
    </ul>
  </div>
  <div class="article">
    <h3>Atenção Primária à Saúde</h3>
    <p>
      A APS é uma das principais portas de entrada do SUS. Desenvolve ações
      de promoção, prevenção, diagnóstico, tratamento, reabilitação e
      acompanhamento contínuo.
    </p>
  </div>
  <div class="article">
    <h3>Vigilância em saúde</h3>
    <p>
      Envolve ações de vigilância epidemiológica, sanitária, ambiental
      e saúde do trabalhador, contribuindo para identificar riscos e
      proteger a população.
    </p>
  </div>
  <div class="article">
    <h3>Promoção da saúde</h3>
    <p>
      Busca ampliar a qualidade de vida por meio de ações intersetoriais,
      participação social, educação em saúde e enfrentamento dos
      determinantes sociais.
    </p>
  </div>
</section>

<section class="container" id="ciencia">
  <h2 class="section-title">Biblioteca científica</h2>
  <p class="intro">Aprenda a pesquisar e avaliar evidências científicas.</p>

  <div class="article">
    <h3>Como ler um artigo científico?</h3>
    <ol>
      <li>Identifique o título e o problema investigado.</li>
      <li>Leia o resumo para conhecer o objetivo.</li>
      <li>Observe o método e o desenho do estudo.</li>
      <li>Analise os resultados e suas limitações.</li>
      <li>Leia a discussão e as conclusões.</li>
      <li>Verifique as referências e a data de publicação.</li>
    </ol>
  </div>

  <h3 style="color:#641f35">Bases científicas para pesquisa</h3>
  <div class="grid">
    <div class="card">
      <h3>BVS</h3>
      <p>Biblioteca Virtual em Saúde, com literatura científica e informações em saúde.</p>
      <a href="https://bvsalud.org/" target="_blank" rel="noopener">Acessar BVS →</a>
    </div>
    <div class="card">
      <h3>SciELO</h3>
      <p>Biblioteca digital de periódicos científicos de acesso aberto.</p>
      <a href="https://scielo.org/" target="_blank" rel="noopener">Acessar SciELO →</a>
    </div>
    <div class="card">
      <h3>PubMed</h3>
      <p>Base de dados de literatura biomédica e ciências da saúde.</p>
      <a href="https://pubmed.ncbi.nlm.nih.gov/" target="_blank" rel="noopener">Acessar PubMed →</a>
    </div>
    <div class="card">
      <h3>Biblioteca Cochrane</h3>
      <p>Revisões sistemáticas e evidências para decisões em saúde.</p>
      <a href="https://www.cochranelibrary.com/" target="_blank" rel="noopener">Acessar Cochrane →</a>
    </div>
  </div>
  <p class="small">
    Os textos desta página são materiais introdutórios autorais.
    Não representam resumos de artigos específicos.
  </p>
</section>

<section class="container" id="videos">
  <h2 class="section-title">Videoteca</h2>
  <p class="intro">Encontre materiais audiovisuais para complementar seus estudos.</p>
  <div class="grid">
    <div class="card">
      <h3>UNA-SUS</h3>
      <p>Cursos e materiais de educação permanente em saúde.</p>
      <a href="https://www.unasus.gov.br/" target="_blank" rel="noopener">Acessar plataforma →</a>
    </div>
    <div class="card">
      <h3>Canal Saúde</h3>
      <p>Produções educativas e conteúdos sobre saúde pública.</p>
      <a href="https://www.canalsaude.fiocruz.br/" target="_blank" rel="noopener">Assistir conteúdos →</a>
    </div>
    <div class="card">
      <h3>Ministério da Saúde</h3>
      <p>Materiais institucionais, campanhas e orientações em saúde.</p>
      <a href="https://www.gov.br/saude/pt-br" target="_blank" rel="noopener">Acessar materiais →</a>
    </div>
  </div>
</section>

<section class="container" id="estudos">
  <h2 class="section-title">Teste seus conhecimentos</h2>
  <p class="intro">Questões introdutórias para revisar conteúdos de enfermagem.</p>

  <div class="article">
    <h3>1. Qual é um dos princípios doutrinários do SUS?</h3>
    <details>
      <summary>Ver resposta</summary>
      <p><b>Resposta: Universalidade.</b> O acesso às ações e serviços de saúde é um direito de todos.</p>
    </details>
  </div>

  <div class="article">
    <h3>2. Qual etapa do Processo de Enfermagem envolve a coleta de dados?</h3>
    <details>
      <summary>Ver resposta</summary>
      <p><b>Resposta: Avaliação de Enfermagem.</b> Nela são obtidos dados subjetivos e objetivos da pessoa atendida.</p>
    </details>
  </div>

  <div class="article">
    <h3>3. Qual é a principal finalidade da higienização das mãos nos serviços de saúde?</h3>
    <details>
      <summary>Ver resposta</summary>
      <p><b>Resposta:</b> Reduzir a transmissão de microrganismos e prevenir infecções relacionadas à assistência à saúde.</p>
    </details>
  </div>

  <div class="article">
    <h3>4. O que significa farmacocinética?</h3>
    <details>
      <summary>Ver resposta</summary>
      <p><b>Resposta:</b> Estudo da absorção, distribuição, metabolismo e excreção dos medicamentos.</p>
    </details>
  </div>
</section>

<section class="container" id="etica">
  <h2 class="section-title">Ética e responsabilidade</h2>
  <div class="article">
    <h3>Privacidade do paciente</h3>
    <p>
      A proteção de dados e da imagem dos pacientes é indispensável.
      Não publique fotografias, vídeos, prontuários, exames ou informações
      que permitam identificar uma pessoa sem base legal e autorização
      adequada.
    </p>
  </div>
  <div class="article">
    <h3>Compromisso com a ciência</h3>
    <p>
      O conhecimento em saúde está em constante atualização. Consulte
      protocolos oficiais, legislação vigente e literatura científica
      antes de utilizar informações na prática profissional.
    </p>
  </div>
  <div class="note">
    O Nurseclick é um projeto educacional independente. Não substitui
    formação profissional, supervisão clínica, protocolos institucionais
    ou orientação dos conselhos profissionais.
  </div>
</section>

</main>

<footer>
  <div class="logo">Nurse<span>click.</span></div>
  <p>Conhecimento que cuida. Ciência que transforma.</p>
  <p>Um espaço de aprendizagem para a comunidade de enfermagem.</p>
  <p class="small">© 2026 Nurseclick — Projeto educacional independente.</p>
</footer>

<script>
function filtrar(){
  const termo=document.getElementById("search").value.toLowerCase();
  document.querySelectorAll(".material").forEach(card=>{
    card.style.display=card.innerText.toLowerCase().includes(termo)?"block":"none";
  });
}
</script>

</body>
</html>

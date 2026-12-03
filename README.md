# https-jhow1609.github.io-
Portfólio Profissional
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jonata Luiz de Oliveira | Desenvolvedor Full-Stack & Engenharia</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">
    <style>
        :root {
            --primary-dark: #0f172a;
            --accent-blue: #2563eb;
            --bg-light: #f8fafc;
        }
        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background-color: var(--bg-light);
            color: #1e293b;
        }
        .hero-section {
            background: linear-gradient(135deg, var(--primary-dark) 0%, #1e3a8a 100%);
            color: white;
            padding: 5rem 0;
        }
        .badge-tech {
            background-color: #e2e8f0;
            color: #0f172a;
            font-weight: 500;
            padding: 0.45em 0.8em;
            margin: 0.2rem;
        }
        .project-card {
            border: none;
            border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        .project-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.15);
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark sticky-top">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">Jonata Oliveira</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse justify-content-end" id="navbarNav">
                <ul class="navbar-nav">
                    <li class="nav-item"><a class="nav-link" href="#sobre">Sobre</a></li>
                    <li class="nav-item"><a class="nav-link" href="#projetos">Projetos & DSM2</a></li>
                    <li class="nav-item"><a class="nav-link" href="#stack">Tecnologias</a></li>
                    <li class="nav-item"><a class="nav-link" href="#contato">Contato</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero -->
    <header class="hero-section text-center">
        <div class="container">
            <span class="badge bg-primary mb-3 px-3 py-2">Desenvolvimento de Software Multiplataforma — FATEC Olímpia</span>
            <h1 class="display-4 fw-bold mb-3">Jonata Luiz de Oliveira</h1>
            <p class="lead mx-auto mb-4" style="max-width: 740px;">
                Desenvolvedor Full-Stack em formação com sólida base analítica em Laboratório de Engenharia, Controle de Qualidade e Supervisão Industrial. Transformo regras de negócio e processos técnicos em sistemas web robustos.
            </p>
            <div class="d-flex justify-content-center gap-3 flex-wrap">
                <a href="https://github.com/Jhow1609/DSM2" target="_blank" class="btn btn-light btn-lg fw-semibold">
                    <i class="bi bi-github me-2"></i>Repositório DSM2
                </a>
                <a href="#projetos" class="btn btn-outline-light btn-lg">Ver Projetos</a>
            </div>
        </div>
    </header>

    <!-- Sobre -->
    <section id="sobre" class="py-5">
        <div class="container">
            <div class="row align-items-center">
                <div class="col-lg-10 mx-auto">
                    <h2 class="fw-bold mb-3 border-bottom pb-2">Perfil Profissional</h2>
                    <p class="fs-5 text-secondary">
                        Com carreira consolidada na área industrial, supervisão de produção e ensaios normativos de componentes elétricos e poliméricos, uno o rigor técnico da engenharia à agilidade do desenvolvimento de software. No 2º semestre de <strong>DSM (FATEC Olímpia)</strong>, desenvolvi aplicações completas aplicando arquitetura <strong>MVC</strong>, modelagem de dados relacional, APIs RESTful e automação documental com Inteligência Artificial.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Projetos -->
    <section id="projetos" class="py-5 bg-white">
        <div class="container">
            <h2 class="fw-bold mb-4 text-center">Projetos Desenvolvidos & Entregas Técnicas</h2>
            <div class="row g-4">
                
                <!-- Projeto 1: SICC -->
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 project-card p-3">
                        <div class="card-body d-flex flex-column">
                            <div class="d-flex justify-content-between align-items-center mb-2">
                                <span class="badge bg-primary">Projeto Integrador / Full-Stack</span>
                                <i class="bi bi-cpu fs-4 text-primary"></i>
                            </div>
                            <h5 class="card-title fw-bold">SICC — Sistema Integrado de Conformidade</h5>
                            <p class="card-text text-muted flex-grow-1">
                                Plataforma para validação automatizada de ensaios laboratoriais (ABNT NBR, EN, ANSI, CPFL). Conta com upload e leitura inteligente de normas PDF via Gemini API, controle de histórico por timestamp e geração de laudos técnicos em PDF com QR Code e assinatura digital.
                            </p>
                            <div class="mt-3">
                                <span class="badge badge-tech">FastAPI</span>
                                <span class="badge badge-tech">SQLAlchemy</span>
                                <span class="badge badge-tech">ReportLab</span>
                                <span class="badge badge-tech">Gemini API</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Projeto 2: Sistema de Orçamentos -->
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 project-card p-3">
                        <div class="card-body d-flex flex-column">
                            <div class="d-flex justify-content-between align-items-center mb-2">
                                <span class="badge bg-info text-dark">Sistema Comercial</span>
                                <i class="bi bi-file-earmark-text fs-4 text-info"></i>
                            </div>
                            <h5 class="card-title fw-bold">Gestor de Orçamentos & Clientes</h5>
                            <p class="card-text text-muted flex-grow-1">
                                Aplicação web com autenticação de usuários, cadastro completo de clientes (CPF/CNPJ, endereço, contato), catálogo de produtos, rastreamento de histórico em banco de dados e emissão de propostas comerciais com assinatura digital do vendedor.
                            </p>
                            <div class="mt-3">
                                <span class="badge badge-tech">Python</span>
                                <span class="badge badge-tech">Flask</span>
                                <span class="badge badge-tech">SQLite</span>
                                <span class="badge badge-tech">Bootstrap 5</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Projeto 3: Oliveira Celulares -->
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 project-card p-3">
                        <div class="card-body d-flex flex-column">
                            <div class="d-flex justify-content-between align-items-center mb-2">
                                <span class="badge bg-success">Arquitetura MVC</span>
                                <i class="bi bi-phone fs-4 text-success"></i>
                            </div>
                            <h5 class="card-title fw-bold">Oliveira Celulares</h5>
                            <p class="card-text text-muted flex-grow-1">
                                Aplicação web estruturada no padrão Model-View-Controller com catálogo dinâmico de smartphones, persistência relacional via ORM e portal integrado de atendimento ao cliente.
                            </p>
                            <div class="mt-3">
                                <span class="badge badge-tech">Python</span>
                                <span class="badge badge-tech">Flask</span>
                                <span class="badge badge-tech">SQLAlchemy</span>
                                <span class="badge badge-tech">HTML5/CSS3</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Projeto 4: Flaskr Refatorado -->
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 project-card p-3">
                        <div class="card-body d-flex flex-column">
                            <div class="d-flex justify-content-between align-items-center mb-2">
                                <span class="badge bg-dark">Desenvolvimento Web II</span>
                                <i class="bi bi-calculator fs-4 text-dark"></i>
                            </div>
                            <h5 class="card-title fw-bold">Flaskr MVC & Calculadoras Trabalhistas</h5>
                            <p class="card-text text-muted flex-grow-1">
                                Refatoração de sistema web para ORM SQLAlchemy, upload seguro de mídia e implementação de módulos em memória para cálculo de IRPF, 13º salário e rescisão trabalhista.
                            </p>
                            <div class="mt-3">
                                <span class="badge badge-tech">Python</span>
                                <span class="badge badge-tech">ORM</span>
                                <span class="badge badge-tech">JavaScript ES6+</span>
                                <span class="badge badge-tech">Bootstrap 5</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Projeto 5: Automação de Leads -->
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 project-card p-3">
                        <div class="card-body d-flex flex-column">
                            <div class="d-flex justify-content-between align-items-center mb-2">
                                <span class="badge bg-warning text-dark">Automação & APIs</span>
                                <i class="bi bi-whatsapp fs-4 text-success"></i>
                            </div>
                            <h5 class="card-title fw-bold">CRM & Follow-up Automatizado</h5>
                            <p class="card-text text-muted flex-grow-1">
                                Sistema de captação de leads com deduplicação em 24h, agendamento de réguas de relacionamento via APScheduler, integração com WhatsApp Cloud API, envio de e-mails e cancelamento automático via webhook.
                            </p>
                            <div class="mt-3">
                                <span class="badge badge-tech">FastAPI</span>
                                <span class="badge badge-tech">APScheduler</span>
                                <span class="badge badge-tech">WhatsApp API</span>
                                <span class="badge badge-tech">Webhooks</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Projeto 6: Repositório DSM2 -->
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 project-card p-3 border border-primary">
                        <div class="card-body d-flex flex-column">
                            <div class="d-flex justify-content-between align-items-center mb-2">
                                <span class="badge bg-primary">Código-Fonte Aberto</span>
                                <i class="bi bi-git fs-4 text-primary"></i>
                            </div>
                            <h5 class="card-title fw-bold">Atividades & Laboratórios DSM2</h5>
                            <p class="card-text text-muted flex-grow-1">
                                Repositório acadêmico reunindo práticas de Engenharia de Software, Banco de Dados Relacional, Estrutura de Dados e Desenvolvimento Web Multiplataforma na FATEC Olímpia.
                            </p>
                            <div class="mt-3">
                                <a href="https://github.com/Jhow1609/DSM2" target="_blank" class="btn btn-sm btn-outline-primary w-100">
                                    Explorar Código no GitHub <i class="bi bi-box-arrow-up-right ms-1"></i>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Stack & Certificações -->
    <section id="stack" class="py-5">
        <div class="container">
            <div class="row g-4">
                <div class="col-md-6">
                    <h3 class="fw-bold mb-3">Competências Técnicas</h3>
                    <div class="p-4 bg-white rounded-3 shadow-sm h-100">
                        <p class="mb-2"><strong>Linguagens:</strong> Python, C#, JavaScript (ES6+), SQL, VBA</p>
                        <p class="mb-2"><strong>Frameworks & Libs:</strong> FastAPI, Flask, SQLAlchemy, .NET Windows Forms, Bootstrap 5, Pandas, ReportLab, APScheduler</p>
                        <p class="mb-0"><strong>Banco de Dados & Ferramentas:</strong> MySQL, SQLite, Git/GitHub, VS Code, Visual Studio, MySQL Workbench</p>
                    </div>
                </div>
                <div class="col-md-6">
                    <h3 class="fw-bold mb-3">Formação & Certificações</h3>
                    <div class="p-4 bg-white rounded-3 shadow-sm h-100">
                        <ul class="list-unstyled mb-0">
                            <li class="mb-2"><i class="bi bi-mortarboard-fill text-primary me-2"></i><strong>Tecnologia em Desenvolvimento de Software Multiplataforma</strong> — FATEC Olímpia (Cursando)</li>
                            <li class="mb-2"><i class="bi bi-cloud-check-fill text-primary me-2"></i><strong>Google Cloud Computing Foundations</strong> — Google Cloud</li>
                            <li class="mb-2"><i class="bi bi-hdd-network-fill text-primary me-2"></i><strong>Fundamentos de Redes</strong> — Cisco Networking Academy</li>
                            <li><i class="bi bi-award-fill text-primary me-2"></i><strong>Técnico em Química & Técnico em Açúcar e Álcool</strong></li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contato -->
    <footer id="contato" class="bg-dark text-white py-4 text-center">
        <div class="container">
            <h4 class="fw-bold mb-3">Vamos conversar?</h4>
            <p class="text-secondary mb-3">Olímpia / Paraíso — SP | Disponível para oportunidades em Desenvolvimento de Software, TI e Operações</p>
            <div class="d-flex justify-content-center gap-3 flex-wrap mb-3">
                <a href="mailto:jonata.sacerdote1993@gmail.com" class="btn btn-outline-light btn-sm">
                    <i class="bi bi-envelope me-1"></i>jonata.sacerdote1993@gmail.com
                </a>
                <a href="https://wa.me/5517997215135" target="_blank" class="btn btn-outline-success btn-sm">
                    <i class="bi bi-whatsapp me-1"></i>(17) 99721-5135
                </a>
                <a href="https://github.com/Jhow1609" target="_blank" class="btn btn-outline-light btn-sm">
                    <i class="bi bi-github me-1"></i>GitHub
                </a>
            </div>
            <small class="text-secondary">&copy; 2026 Jonata Luiz de Oliveira. Todos os direitos reservados.</small>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

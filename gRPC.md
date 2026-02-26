<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sentinel gRPC – Especificação Técnica</h1>
<p>Este documento descreve o serviço Sentinel, suas mensagens, contrato gRPC e o processo de geração de clientes para múltiplas linguagens.</p>
<p>O arquivo <code>.proto</code> oficial está localizado em <code>proto/cardinal.proto</code> no repositório.</p>
<hr>
<h2>Visão Geral do Serviço</h2>
<p>O Sentinel é um serviço gRPC responsável por supervisionar agentes distribuídos. Ele opera no modelo request/response (unário) ou streaming bidirecional, permitindo a troca contínua de estado (telemetria) por decisões de controle (ações).</p>
<hr>
<h2>Definição do Serviço</h2>
<pre><code class="language-proto">service Sentinel {
  // Sync troca o estado atual do agente por uma decisão do controlador.
  // Pode ser utilizado como RPC unário ou streaming bidirecional.
  rpc Sync (Pulse) returns (Reaction);
}
</code></pre>
<hr>
<h2>Contratos de Mensagens</h2>
<h3>Pulse (Entrada)</h3>
<p>Mensagem enviada pelo agente supervisionado ao Cardinal, representando um snapshot do estado atual do sistema.</p>

Campo | Tipo | Tag | Obrigatório | Descrição
-- | -- | -- | -- | --
agent_id | string | 1 | Sim | Identificador único do agente. Utilizado para resolução de regras e contexto de execução.
timestamp | int64 | 2 | Sim | Unix Timestamp (UTC) do momento da coleta, usado para auditoria e correlação temporal.
telemetry | map | 3 | Não | Conjunto extensível de métricas e estados. Valores numéricos devem ser serializados como string.


<hr>
<h2>Geração de Clientes gRPC</h2>
<p>A geração de clientes é feita a partir do compilador <code>protoc</code>. Certifique-se de que o compilador e os plugins da linguagem alvo estejam instalados.</p>
<h3>Pré-requisitos Gerais</h3>
<ul>
<li><code>protoc</code> ≥ 3.20</li>
<li>Arquivo <code>cardinal.proto</code></li>
</ul>
<hr>
<h3>Python</h3>
<pre><code class="language-bash">python -m grpc_tools.protoc \
  -I./proto \
  --python_out=. \
  --grpc_python_out=. \
  ./proto/cardinal.proto
</code></pre>
<p>Arquivos gerados:</p>
<ul>
<li><code>cardinal_pb2.py</code></li>
<li><code>cardinal_pb2_grpc.py</code></li>
</ul>
<hr>
<h3>Java</h3>
<pre><code class="language-bash">protoc \
  -I=./proto \
  --java_out=./generated \
  --grpc-java_out=./generated \
  ./proto/cardinal.proto
</code></pre>
<p>Arquivos gerados:</p>
<ul>
<li>Classes Java para mensagens (<code>Pulse</code>, <code>Reaction</code>)</li>
<li>Stub gRPC (<code>SentinelGrpc</code>)</li>
</ul>
<p>Dependências comuns (Gradle):</p>
<ul>
<li><code>io.grpc:grpc-netty-shaded</code></li>
<li><code>io.grpc:grpc-protobuf</code></li>
<li><code>io.grpc:grpc-stub</code></li>
</ul>
<hr>
<h3>C# (.NET)</h3>
<pre><code class="language-bash">protoc \
  -I=./proto \
  --csharp_out=./generated \
  --grpc_out=./generated \
  --plugin=protoc-gen-grpc=grpc_csharp_plugin \
  ./proto/cardinal.proto
</code></pre>
<p>Arquivos gerados:</p>
<ul>
<li>Classes C# para mensagens</li>
<li>Cliente gRPC (<code>Sentinel.SentinelClient</code>)</li>
</ul>
<p>Pacotes NuGet:</p>
<ul>
<li><code>Grpc.Net.Client</code></li>
<li><code>Google.Protobuf</code></li>
<li><code>Grpc.Tools</code></li>
</ul>
<hr>
<h3>Node.js</h3>
<pre><code class="language-bash">npm install @grpc/grpc-js @grpc/proto-loader
</code></pre>
<p>Carregamento dinâmico do <code>.proto</code>:</p>
<pre><code class="language-js">const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('proto/cardinal.proto');
const proto = grpc.loadPackageDefinition(packageDef);

const client = new proto.Sentinel('localhost:50051', grpc.credentials.createInsecure());
</code></pre>
<blockquote>
<p><strong>Observação:</strong> Em Node.js, a prática recomendada é o uso de carregamento dinâmico em vez de código gerado estaticamente.</p>
</blockquote>
<hr>
<h2>Considerações de Versionamento</h2>
<ul>
<li>Mudanças devem preservar compatibilidade backward sempre que possível.</li>
<li>Novos campos devem ser adicionados com tags inéditas.</li>
<li>Campos não reconhecidos são ignorados automaticamente pelos clientes.</li>
</ul>
<hr>
<h2>Segurança e Observabilidade</h2>
<ul>
<li>Recomenda-se o uso de mTLS para autenticação entre agentes e o Cardinal.</li>
<li>O campo <code>trace_id</code> deve ser propagado para logs, métricas e sistemas de tracing distribuído (ex: OpenTelemetry).</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
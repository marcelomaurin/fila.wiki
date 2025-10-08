<html>
<body>
<!--StartFragment--><h1 data-start="154" data-end="179">Contador (projeto FILA)</h1>
<p data-start="181" data-end="319">Utilitário de <strong data-start="195" data-end="215">linha de comando</strong> para registrar atendimentos em <strong data-start="247" data-end="257">SQLite</strong> via <strong data-start="262" data-end="273">ZeosLib</strong>.<br data-start="274" data-end="277">
Insere em <code data-start="287" data-end="318">registro(guiche, senha, tipo)</code>.</p>
<ul data-start="321" data-end="478">
<li data-start="321" data-end="366">
<p data-start="323" data-end="366">Plataforma alvo: <strong data-start="340" data-end="351">Windows</strong> (32/64 bits)</p>
</li>
<li data-start="367" data-end="398">
<p data-start="369" data-end="398">Binário: <strong data-start="378" data-end="396"><code data-start="380" data-end="394">contador.exe</code></strong></p>
</li>
<li data-start="399" data-end="478">
<p data-start="401" data-end="478">Configuração: <strong data-start="415" data-end="431"><code data-start="417" data-end="429">config.cfg</code></strong> (gerado automaticamente ao lado do executável)</p>
</li>
</ul>
<hr data-start="480" data-end="483">
<h3 data-start="485" data-end="501">📚 Navegação</h3>
<ul data-start="502" data-end="603">
<li data-start="502" data-end="518">
<p data-start="504" data-end="518">[[Instalação]]</p>
</li>
<li data-start="519" data-end="537">
<p data-start="521" data-end="537">[[Configuração]]</p>
</li>
<li data-start="538" data-end="547">
<p data-start="540" data-end="547">[[Uso]]</p>
</li>
<li data-start="548" data-end="571">
<p data-start="550" data-end="571">[[Esquema da Tabela]]</p>
</li>
<li data-start="572" data-end="593">
<p data-start="574" data-end="593">[[Troubleshooting]]</p>
</li>
<li data-start="594" data-end="603">
<p data-start="596" data-end="603">[[FAQ]]</p>
</li>
</ul>
<hr data-start="605" data-end="608">
<h3 data-start="610" data-end="628">🔎 Visão Geral</h3>
<p data-start="629" data-end="672">Ao iniciar, o programa exibe um banner com:</p>
<ul data-start="673" data-end="766">
<li data-start="673" data-end="707">
<p data-start="675" data-end="707">Nome do projeto, autor e contato</p>
</li>
<li data-start="708" data-end="766">
<p data-start="710" data-end="766"><strong data-start="710" data-end="734">Plataforma compilada</strong> (Windows, CPU e <strong data-start="751" data-end="765">32/64 bits</strong>)</p>
</li>
</ul>
<p data-start="768" data-end="886">A conexão com o banco usa <code data-start="794" data-end="806">config.cfg</code>. Se o arquivo não existir, ele é <strong data-start="840" data-end="866">criado automaticamente</strong> com valores padrão.</p>
<hr data-start="888" data-end="891">
<h3 data-start="893" data-end="910">⚡️ Requisitos</h3>
<ul data-start="911" data-end="1160">
<li data-start="911" data-end="936">
<p data-start="913" data-end="936">Windows (32 ou 64 bits)</p>
</li>
<li data-start="937" data-end="1160">
<p data-start="939" data-end="997"><code data-start="939" data-end="952">sqlite3.dll</code> compatível com a arquitetura do executável</p>
<ul data-start="1000" data-end="1160">
<li data-start="1000" data-end="1046">
<p data-start="1002" data-end="1046">64-bit → <code data-start="1011" data-end="1044">C:\Windows\System32\sqlite3.dll</code></p>
</li>
<li data-start="1049" data-end="1095">
<p data-start="1051" data-end="1095">32-bit → <code data-start="1060" data-end="1093">C:\Windows\SysWOW64\sqlite3.dll</code></p>
</li>
<li data-start="1098" data-end="1160">
<p data-start="1100" data-end="1160">ou <strong data-start="1103" data-end="1146"><code data-start="1105" data-end="1118">sqlite3.dll</code> ao lado do <code data-start="1130" data-end="1144">contador.exe</code></strong> (recomendado)</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1162" data-end="1165">
<h2 data-start="1167" data-end="1185"><code data-start="1170" data-end="1185">Instalação.md</code></h2>
<h1 data-start="1187" data-end="1199">Instalação</h1>
<ol data-start="1201" data-end="1692">
<li data-start="1201" data-end="1398">
<p data-start="1204" data-end="1260"><strong data-start="1204" data-end="1213">Copie</strong> os arquivos para uma pasta de sua preferência:</p>
<ul data-start="1264" data-end="1398">
<li data-start="1264" data-end="1280">
<p data-start="1266" data-end="1280"><code data-start="1266" data-end="1280">contador.exe</code></p>
</li>
<li data-start="1284" data-end="1341">
<p data-start="1286" data-end="1341"><code data-start="1286" data-end="1298">config.cfg</code> <em data-start="1299" data-end="1341">(opcional — será criado automaticamente)</em></p>
</li>
<li data-start="1345" data-end="1398">
<p data-start="1347" data-end="1398"><code data-start="1347" data-end="1360">sqlite3.dll</code> <em data-start="1361" data-end="1398">(recomendado deixar ao lado do exe)</em></p>
</li>
</ul>
</li>
<li data-start="1400" data-end="1538">
<p data-start="1403" data-end="1430"><strong data-start="1403" data-end="1429">Confirme a arquitetura</strong>:</p>
<ul data-start="1434" data-end="1538">
<li data-start="1434" data-end="1484">
<p data-start="1436" data-end="1484"><code data-start="1436" data-end="1450">contador.exe</code> 64-bit → use <code data-start="1464" data-end="1477">sqlite3.dll</code> 64-bit</p>
</li>
<li data-start="1488" data-end="1538">
<p data-start="1490" data-end="1538"><code data-start="1490" data-end="1504">contador.exe</code> 32-bit → use <code data-start="1518" data-end="1531">sqlite3.dll</code> 32-bit</p>
</li>
</ul>
</li>
<li data-start="1540" data-end="1692">
<p data-start="1543" data-end="1635">(Opcional) <strong data-start="1554" data-end="1564">Defina</strong> um diretório de dados (ex.: <code data-start="1593" data-end="1609">C:\dados\fila\</code>) e ajuste o <code data-start="1622" data-end="1634">config.cfg</code>:</p>
<ul data-start="1639" data-end="1692">
<li data-start="1639" data-end="1664">
<p data-start="1641" data-end="1664"><code data-start="1641" data-end="1664">dbpath=C:\dados\fila\</code></p>
</li>
<li data-start="1668" data-end="1692">
<p data-start="1670" data-end="1692"><code data-start="1670" data-end="1692">database=contador.db</code></p>
</li>
</ul>
</li>
</ol>
<blockquote data-start="1694" data-end="1805">
<p data-start="1696" data-end="1805">Dica: Evite pastas com restrição de escrita (ex.: <code data-start="1746" data-end="1764">C:\Program Files</code>), a não ser que rode como administrador.</p>
</blockquote>
<hr data-start="1807" data-end="1810">
<h2 data-start="1812" data-end="1832"><code data-start="1815" data-end="1832">Configuração.md</code></h2>
<h1 data-start="1834" data-end="1863">Configuração (<code data-start="1850" data-end="1862">config.cfg</code>)</h1>
<p data-start="1865" data-end="1965">O arquivo <strong data-start="1875" data-end="1891"><code data-start="1877" data-end="1889">config.cfg</code></strong> fica ao lado do executável e é <strong data-start="1923" data-end="1949">gerado automaticamente</strong> se não existir.</p>
<h3 data-start="1967" data-end="1980">Estrutura</h3>
<pre class="overflow-visible!" data-start="1981" data-end="2215"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[database]</span></span><span>
</span><span><span class="hljs-attr">protocol</span></span><span>=sqlite-</span><span><span class="hljs-number">3</span></span><span>
</span><span><span class="hljs-attr">dbpath</span></span><span>=.\                   </span><span><span class="hljs-comment">; pasta do banco (relativa ao exe ou absoluta)</span></span><span>
</span><span><span class="hljs-attr">database</span></span><span>=contador.db        </span><span><span class="hljs-comment">; arquivo .db</span></span><span>
</span><span><span class="hljs-attr">driverpath</span></span><span>=.\sqlite3.dll    </span><span><span class="hljs-comment">; caminho da DLL do SQLite (relativo ou absoluto)</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="2217" data-end="2229">Exemplos</h3>
<p data-start="2231" data-end="2268"><strong data-start="2231" data-end="2268">Padrão (DLL e DB ao lado do exe):</strong></p>
<pre class="overflow-visible!" data-start="2269" data-end="2364"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[database]</span></span><span>
</span><span><span class="hljs-attr">protocol</span></span><span>=sqlite-</span><span><span class="hljs-number">3</span></span><span>
</span><span><span class="hljs-attr">dbpath</span></span><span>=.\
</span><span><span class="hljs-attr">database</span></span><span>=contador.db
</span><span><span class="hljs-attr">driverpath</span></span><span>=.\sqlite3.dll
</span></span></code></div></div></pre>
<p data-start="2366" data-end="2403"><strong data-start="2366" data-end="2403">DLL do sistema (Windows 64 bits):</strong></p>
<pre class="overflow-visible!" data-start="2404" data-end="2529"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[database]</span></span><span>
</span><span><span class="hljs-attr">protocol</span></span><span>=sqlite-</span><span><span class="hljs-number">3</span></span><span>
</span><span><span class="hljs-attr">dbpath</span></span><span>=C:\dados\fila\
</span><span><span class="hljs-attr">database</span></span><span>=contador.db
</span><span><span class="hljs-attr">driverpath</span></span><span>=C:\Windows\System32\sqlite3.dll
</span></span></code></div></div></pre>
<blockquote data-start="2531" data-end="2797">
<p data-start="2533" data-end="2548"><strong data-start="2533" data-end="2548">Observações</strong></p>
<ul data-start="2551" data-end="2797">
<li data-start="2551" data-end="2625">
<p data-start="2553" data-end="2625">Caminhos <strong data-start="2562" data-end="2575">relativos</strong> são resolvidos a partir da pasta do executável.</p>
</li>
<li data-start="2628" data-end="2717">
<p data-start="2630" data-end="2717">O SQLite cria o arquivo de banco se não existir, desde que haja permissão de escrita.</p>
</li>
<li data-start="2720" data-end="2797">
<p data-start="2722" data-end="2797">Certifique-se de que a <strong data-start="2745" data-end="2752">DLL</strong> corresponde à <strong data-start="2767" data-end="2782">arquitetura</strong> do executável.</p>
</li>
</ul>
</blockquote>
<hr data-start="2799" data-end="2802">
<h2 data-start="2804" data-end="2815"><code data-start="2807" data-end="2815">Uso.md</code></h2>
<h1 data-start="2817" data-end="2822">Uso</h1>
<h3 data-start="2824" data-end="2835">Sintaxe</h3>
<pre class="overflow-visible!" data-start="2836" data-end="2895"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>contador.exe &lt;guiche:</span><span><span class="hljs-built_in">int</span></span><span>&gt; &lt;senha:</span><span><span class="hljs-built_in">string</span></span><span>&gt; &lt;tipo:</span><span><span class="hljs-built_in">int</span></span><span>&gt;
</span></span></code></div></div></pre>
<h3 data-start="2897" data-end="2931">Parâmetros (ordem obrigatória)</h3>
<ol data-start="2932" data-end="3085">
<li data-start="2932" data-end="2982">
<p data-start="2935" data-end="2982"><strong data-start="2935" data-end="2945">guiche</strong> — inteiro do guichê de atendimento</p>
</li>
<li data-start="2983" data-end="3035">
<p data-start="2986" data-end="3035"><strong data-start="2986" data-end="2995">senha</strong> — texto/alfanumérico da senha chamada</p>
</li>
<li data-start="3036" data-end="3085">
<p data-start="3039" data-end="3085"><strong data-start="3039" data-end="3047">tipo</strong> — inteiro (inserido na coluna <code data-start="3078" data-end="3084">tipo</code>)</p>
</li>
</ol>
<h3 data-start="3087" data-end="3096">Ajuda</h3>
<pre class="overflow-visible!" data-start="3097" data-end="3120"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>contador.exe /h
</span></span></code></div></div></pre>
<h3 data-start="3122" data-end="3134">Exemplos</h3>
<pre class="overflow-visible!" data-start="3135" data-end="3189"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bat"><span>contador.exe 3 A015 1
contador.exe 5 B002 2
</span></code></div></div></pre>
<h3 data-start="3191" data-end="3214">Saídas (exit codes)</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Código | Significado
-- | --
0 | Sucesso
1 | Erro de parâmetros
2 | Erro em tempo de execução (DLL, conexão, INSERT)

</div></div>
<hr data-start="3526" data-end="3529">
<h2 data-start="3531" data-end="3556"><code data-start="3534" data-end="3556">Esquema da Tabela.md</code></h2>
<h1 data-start="3558" data-end="3577">Esquema da Tabela</h1>
<p data-start="3579" data-end="3661">O programa <strong data-start="3590" data-end="3602">não cria</strong> a tabela automaticamente. Ela deve existir com as colunas:</p>
<pre class="overflow-visible!" data-start="3663" data-end="3910"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">CREATE</span></span><span> </span><span><span class="hljs-keyword">TABLE</span></span><span> registro (
  id_registro     </span><span><span class="hljs-type">INTEGER</span></span><span> </span><span><span class="hljs-keyword">PRIMARY</span></span><span> KEY AUTOINCREMENT,
  dthrregisrtro   DATETIME </span><span><span class="hljs-keyword">DEFAULT</span></span><span> (datetime(</span><span><span class="hljs-string">'now'</span></span><span>)),
  guiche          </span><span><span class="hljs-type">INT</span></span><span> </span><span><span class="hljs-keyword">NOT</span></span><span> </span><span><span class="hljs-keyword">NULL</span></span><span>,
  senha           </span><span><span class="hljs-type">VARCHAR</span></span><span>(</span><span><span class="hljs-number">15</span></span><span>) </span><span><span class="hljs-keyword">NOT</span></span><span> </span><span><span class="hljs-keyword">NULL</span></span><span>,
  tipo            </span><span><span class="hljs-type">INT</span></span><span> </span><span><span class="hljs-keyword">NOT</span></span><span> </span><span><span class="hljs-keyword">NULL</span></span><span>
);
</span></span></code></div></div></pre>
<h3 data-start="3912" data-end="3963">Atualizando tabela existente (se faltar <code data-start="3956" data-end="3962">tipo</code>)</h3>
<pre class="overflow-visible!" data-start="3964" data-end="4035"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">ALTER</span></span><span> </span><span><span class="hljs-keyword">TABLE</span></span><span> registro </span><span><span class="hljs-keyword">ADD</span></span><span> </span><span><span class="hljs-keyword">COLUMN</span></span><span> tipo </span><span><span class="hljs-type">INT</span></span><span> </span><span><span class="hljs-keyword">NOT</span></span><span> </span><span><span class="hljs-keyword">NULL</span></span><span> </span><span><span class="hljs-keyword">DEFAULT</span></span><span> </span><span><span class="hljs-number">0</span></span><span>;
</span></span></code></div></div></pre>
<hr data-start="4037" data-end="4040">
<h2 data-start="4042" data-end="4065"><code data-start="4045" data-end="4065">Troubleshooting.md</code></h2>
<h1 data-start="4067" data-end="4084">Troubleshooting</h1>
<h3 data-start="4086" data-end="4131">“Requested database driver was not found”</h3>
<ul data-start="4132" data-end="4397">
<li data-start="4132" data-end="4263">
<p data-start="4134" data-end="4177">Verifique <strong data-start="4144" data-end="4160"><code data-start="4146" data-end="4158">driverpath</code></strong> no <code data-start="4164" data-end="4176">config.cfg</code>:</p>
<ul data-start="4180" data-end="4263">
<li data-start="4180" data-end="4222">
<p data-start="4182" data-end="4222">Aponta para <strong data-start="4194" data-end="4211"><code data-start="4196" data-end="4209">sqlite3.dll</code></strong> existente?</p>
</li>
<li data-start="4225" data-end="4263">
<p data-start="4227" data-end="4263">Arquitetura compatível (32/64 bits)?</p>
</li>
</ul>
</li>
<li data-start="4264" data-end="4365">
<p data-start="4266" data-end="4326">Teste deixar <code data-start="4279" data-end="4292">sqlite3.dll</code> <strong data-start="4293" data-end="4318">ao lado do executável</strong> e usar:</p>
<pre class="overflow-visible!" data-start="4329" data-end="4365"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">driverpath</span></span><span>=.\sqlite3.dll
</span></span></code></div></div></pre>
</li>
<li data-start="4366" data-end="4397">
<p data-start="4368" data-end="4397">Confirme <code data-start="4377" data-end="4396">protocol=sqlite-3</code>.</p>
</li>
</ul>
<hr data-start="4399" data-end="4402">
<h3 data-start="4404" data-end="4448">“ERRO: sqlite3.dll nao encontrada em: …”</h3>
<ul data-start="4449" data-end="4632">
<li data-start="4449" data-end="4538">
<p data-start="4451" data-end="4538">Ajuste <code data-start="4458" data-end="4470">driverpath</code> para o <strong data-start="4478" data-end="4497">caminho correto</strong> ou coloque <code data-start="4509" data-end="4522">sqlite3.dll</code> ao lado do exe.</p>
</li>
<li data-start="4539" data-end="4632">
<p data-start="4541" data-end="4632">64 bits → <code data-start="4551" data-end="4584">C:\Windows\System32\sqlite3.dll</code><br data-start="4584" data-end="4587">
32 bits → <code data-start="4599" data-end="4632">C:\Windows\SysWOW64\sqlite3.dll</code></p>
</li>
</ul>
<hr data-start="4634" data-end="4637">
<h3 data-start="4639" data-end="4669">“Tabela/coluna não existe”</h3>
<ul data-start="4670" data-end="4751">
<li data-start="4670" data-end="4751">
<p data-start="4672" data-end="4751">Garanta a existência da tabela e da coluna <code data-start="4715" data-end="4721">tipo</code> (veja [[Esquema da Tabela]]).</p>
</li>
</ul>
<hr data-start="4753" data-end="4756">
<h3 data-start="4758" data-end="4789">“Acesso negado / Permissão”</h3>
<ul data-start="4790" data-end="4925">
<li data-start="4790" data-end="4873">
<p data-start="4792" data-end="4873">Use uma pasta onde o usuário tenha <strong data-start="4827" data-end="4848">leitura e escrita</strong> (ex.: <code data-start="4855" data-end="4871">C:\dados\fila\</code>).</p>
</li>
<li data-start="4874" data-end="4925">
<p data-start="4876" data-end="4925">Evite pastas protegidas sem privilégios elevados.</p>
</li>
</ul>
<hr data-start="4927" data-end="4930">
<h2 data-start="4932" data-end="4943"><code data-start="4935" data-end="4943">FAQ.md</code></h2>
<h1 data-start="4945" data-end="4950">FAQ</h1>
<p data-start="4952" data-end="5085"><strong data-start="4952" data-end="4989">O banco é criado automaticamente?</strong><br data-start="4989" data-end="4992">
Sim, o arquivo <code data-start="5007" data-end="5012">.db</code> é criado quando a conexão abre, se houver permissão de escrita na pasta.</p>
<p data-start="5087" data-end="5161"><strong data-start="5087" data-end="5119">Posso mudar o nome do banco?</strong><br data-start="5119" data-end="5122">
Sim, ajuste <code data-start="5134" data-end="5144">database</code> no <code data-start="5148" data-end="5160">config.cfg</code>.</p>
<p data-start="5163" data-end="5279"><strong data-start="5163" data-end="5199">Posso usar caminhos com espaços?</strong><br data-start="5199" data-end="5202">
Sim. Use caminhos sem aspas no <code data-start="5233" data-end="5245">config.cfg</code>. O programa resolve corretamente.</p>
<p data-start="5281" data-end="5380"><strong data-start="5281" data-end="5318">Como vejo a plataforma compilada?</strong><br data-start="5318" data-end="5321">
Ao iniciar, o banner mostra <strong data-start="5349" data-end="5379">Windows + CPU + 32/64 bits</strong>.</p>
<p data-start="5382" data-end="5578"><strong data-start="5382" data-end="5425">A DLL precisa estar no PATH do sistema?</strong><br data-start="5425" data-end="5428">
Não. Basta apontar <code data-start="5447" data-end="5459">driverpath</code> para um caminho <strong data-start="5476" data-end="5486">válido</strong> (relativo ou absoluto). Colocar <code data-start="5519" data-end="5532">sqlite3.dll</code> ao lado do executável é a forma mais simples.</p>
<hr data-start="5580" data-end="5583">
<h3 data-start="5585" data-end="5602">Links Rápidos</h3>
<ul data-start="5603" data-end="5715">
<li data-start="5603" data-end="5613">
<p data-start="5605" data-end="5613">[[Home]]</p>
</li>
<li data-start="5614" data-end="5630">
<p data-start="5616" data-end="5630">[[Instalação]]</p>
</li>
<li data-start="5631" data-end="5649">
<p data-start="5633" data-end="5649">[[Configuração]]</p>
</li>
<li data-start="5650" data-end="5659">
<p data-start="5652" data-end="5659">[[Uso]]</p>
</li>
<li data-start="5660" data-end="5683">
<p data-start="5662" data-end="5683">[[Esquema da Tabela]]</p>
</li>
<li data-start="5684" data-end="5705">
<p data-start="5686" data-end="5705">[[Troubleshooting]]</p>
</li>
<li data-start="5706" data-end="5715">
<p data-start="5708" data-end="5715">[[FAQ]]</p></li></ul><!--EndFragment-->
</body>
</html>
[Doc own training](https://github.com/LearningRbcRegistry/WikiPictures/blob/master/Spring.docx)
tuto and projects:
------------
Training Spring (it was in french): http://rbc.labs.retengr.com/
Final training package: https://github.com/LearningRbcRegistry/WikiPictures/blob/master/Workshop%2BJava%2B-%2BRETENGR.zip
-----------------------------
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <meta http-equiv="Content-Style-Type" content="text/css" />
  <meta name="generator" content="pandoc" />
  <title></title>
  <style type="text/css">code{white-space: pre;}</style>
  <style type="text/css">
div.sourceCode { overflow-x: auto; }
table.sourceCode, tr.sourceCode, td.lineNumbers, td.sourceCode {
  margin: 0; padding: 0; vertical-align: baseline; border: none; }
table.sourceCode { width: 100%; line-height: 100%; }
td.lineNumbers { text-align: right; padding-right: 4px; padding-left: 4px; color: #aaaaaa; border-right: 1px solid #aaaaaa; }
td.sourceCode { padding-left: 5px; }
code > span.kw { color: #007020; font-weight: bold; } /* Keyword */
code > span.dt { color: #902000; } /* DataType */
code > span.dv { color: #40a070; } /* DecVal */
code > span.bn { color: #40a070; } /* BaseN */
code > span.fl { color: #40a070; } /* Float */
code > span.ch { color: #4070a0; } /* Char */
code > span.st { color: #4070a0; } /* String */
code > span.co { color: #60a0b0; font-style: italic; } /* Comment */
code > span.ot { color: #007020; } /* Other */
code > span.al { color: #ff0000; font-weight: bold; } /* Alert */
code > span.fu { color: #06287e; } /* Function */
code > span.er { color: #ff0000; font-weight: bold; } /* Error */
code > span.wa { color: #60a0b0; font-weight: bold; font-style: italic; } /* Warning */
code > span.cn { color: #880000; } /* Constant */
code > span.sc { color: #4070a0; } /* SpecialChar */
code > span.vs { color: #4070a0; } /* VerbatimString */
code > span.ss { color: #bb6688; } /* SpecialString */
code > span.im { } /* Import */
code > span.va { color: #19177c; } /* Variable */
code > span.cf { color: #007020; font-weight: bold; } /* ControlFlow */
code > span.op { color: #666666; } /* Operator */
code > span.bu { } /* BuiltIn */
code > span.ex { } /* Extension */
code > span.pp { color: #bc7a00; } /* Preprocessor */
code > span.at { color: #7d9029; } /* Attribute */
code > span.do { color: #ba2121; font-style: italic; } /* Documentation */
code > span.an { color: #60a0b0; font-weight: bold; font-style: italic; } /* Annotation */
code > span.cv { color: #60a0b0; font-weight: bold; font-style: italic; } /* CommentVar */
code > span.in { color: #60a0b0; font-weight: bold; font-style: italic; } /* Information */
  </style>
  <link rel="stylesheet" href="https://cdn.rawgit.com/dashed/6714393/raw/ae966d9d0806eb1e24462d88082a0264438adc50/github-pandoc.css" type="text/css" />
</head>
<body>
<h2 id="sommaire">Sommaire</h2>
<ul>
<li><a href="#bdd">Installation de la base de données</a></li>
<li><a href="#tx">Gestion des transaction</a></li>
<li><a href="#templates">Utilisation des templates</a></li>
<li><a href="#jpa">Utilisation de JPA &amp; Hibernate</a></li>
<li><a href="#rest">REST</a></li>
<li><a href="#springboot">Spring Boot</a></li>
<li><a href="#springbatch">Spring Batch</a></li>
<li><a href="#jms">JMS</a></li>
<li><a href="#jmx">JMX</a></li>
<li><a href="#api">API D'administration</a></li>
</ul>
<p><a href="https://s3-eu-west-1.amazonaws.com/com.retengr.depot/RBC-WORKSHOP/Workshop+Java+-+RETENGR.zip">Télécharger les ressources de la formation</a></p>
<h2 id="base-de-données"><a name="bdd"></a>Base De Données</h2>
<h3 id="téléchargement">Téléchargement</h3>
<p>La base de données que nous allons utiliser est HSQLDB. Téléchargez là <a href="https://s3-eu-west-1.amazonaws.com/com.retengr.depot/RBC-WORKSHOP/database.tar.gz">ici</a></p>
<h3 id="démarrage">Démarrage</h3>
<p>Une fois téléchargée et décompressée, la base de données peut être démarré depuis un <em>shell</em> en utilisant la ligne de commmande mentionnée dans le fichier <em>README</em>:</p>
<pre class="shell"><code>java -cp .\hsqldb\lib\hsqldb.jar  org.hsqldb.Server -database.0 file:mydb -dbname.0 db</code></pre>
<p>Un petit outil d'admistration vous permettant d'exécuter des requêtes peu-être lancé en utilisant la commande suivante:</p>
<pre class="shell"><code>java -cp .\hsqldb\lib\hsqldb.jar  org.hsqldb.util.DatabaseManagerSwing</code></pre>
<p>Les informations de connexion à cette base de données sont:</p>
<ul>
<li>URL: <code>jdbc:hsqldb:hsql://localhost/db</code></li>
<li>Identifant: <code>sa</code></li>
<li>Mot de passe: <em>vide</em></li>
</ul>
<h3 id="création-du-schéma-jeu-de-données">Création du schéma &amp; jeu de données</h3>
<ul>
<li>Utilisez le manager que vous venez de démarrer afin de créer les tables <code>CLIENT</code> et <code>COMPTE</code></li>
</ul>
<div class="sourceCode"><pre class="sourceCode sql"><code class="sourceCode sql"><span class="kw">DROP</span> <span class="kw">TABLE</span> COMPTE <span class="kw">if</span> <span class="kw">exists</span>;
<span class="kw">DROP</span> <span class="kw">TABLE</span> CLIENT  <span class="kw">if</span> <span class="kw">exists</span>;


<span class="co">/* Creating table CLIENT */</span>
<span class="kw">CREATE</span> <span class="kw">TABLE</span> CLIENT (
    <span class="kw">ID</span> <span class="dt">integer</span> identity <span class="kw">PRIMARY</span> <span class="kw">KEY</span> ,
    NOM <span class="dt">varchar</span>(<span class="dv">40</span>) <span class="kw">not</span> <span class="kw">null</span>,
    PRENOM <span class="dt">varchar</span>(<span class="dv">40</span>) <span class="kw">not</span> <span class="kw">null</span>,
    <span class="kw">UNIQUE</span> (<span class="kw">ID</span>)
);

<span class="co">/*  Creating table COMPTE */</span>
<span class="kw">CREATE</span> <span class="kw">TABLE</span> COMPTE (
    <span class="kw">ID</span> <span class="dt">integer</span> identity <span class="kw">PRIMARY</span> <span class="kw">KEY</span> ,
    NUMERO <span class="dt">int</span> <span class="kw">not</span> <span class="kw">null</span>,
    SOLDE <span class="dt">integer</span>,
    FK_CLIENT <span class="dt">integer</span>,
    DESCRIPTION <span class="dt">varchar</span>,
    <span class="kw">FOREIGN</span> <span class="kw">KEY</span> (FK_CLIENT) <span class="kw">REFERENCES</span> CLIENT,
    <span class="kw">UNIQUE</span> (<span class="kw">ID</span>)
);</code></pre></div>
<ul>
<li>Puis insérez le jeu de test suivant:</li>
</ul>
<div class="sourceCode"><pre class="sourceCode sql"><code class="sourceCode sql"><span class="kw">INSERT</span> <span class="kw">INTO</span> CLIENT (<span class="kw">ID</span>, NOM, PRENOM) <span class="kw">VALUES</span> (<span class="st">&#39;1&#39;</span>, <span class="st">&#39;Zidane&#39;</span>, <span class="st">&#39;Zinedine&#39;</span> );   
<span class="kw">INSERT</span> <span class="kw">INTO</span> CLIENT (<span class="kw">ID</span>, NOM, PRENOM) <span class="kw">VALUES</span> (<span class="st">&#39;2&#39;</span>, <span class="st">&#39;Platini&#39;</span>, <span class="st">&#39;Michel&#39;</span> );
<span class="kw">INSERT</span> <span class="kw">INTO</span> CLIENT (<span class="kw">ID</span>, NOM, PRENOM) <span class="kw">VALUES</span> (<span class="st">&#39;3&#39;</span>, <span class="st">&#39;Papin&#39;</span>, <span class="st">&#39;Jean-Pierre&#39;</span> );
    
<span class="kw">INSERT</span> <span class="kw">INTO</span> COMPTE (<span class="kw">ID</span>, NUMERO, SOLDE, DESCRIPTION, FK_CLIENT) <span class="kw">VALUES</span> (<span class="st">&#39;5&#39;</span>, <span class="dv">1000</span>,<span class="dv">10000</span>,<span class="st">&#39;Compte Courant&#39;</span>,<span class="dv">1</span> );
<span class="kw">INSERT</span> <span class="kw">INTO</span> COMPTE (<span class="kw">ID</span>, NUMERO, SOLDE, DESCRIPTION,  FK_CLIENT) <span class="kw">VALUES</span> (<span class="st">&#39;1&#39;</span>, <span class="dv">1001</span>,<span class="dv">20000</span>,<span class="st">&#39;Compte Courant&#39;</span>,<span class="dv">2</span> );
<span class="kw">INSERT</span> <span class="kw">INTO</span> COMPTE (<span class="kw">ID</span>, NUMERO, SOLDE, DESCRIPTION, FK_CLIENT) <span class="kw">VALUES</span> (<span class="st">&#39;2&#39;</span>, <span class="dv">1002</span>,<span class="dv">30000</span>,<span class="st">&#39;Compte Courant&#39;</span>,<span class="dv">3</span> );
<span class="kw">INSERT</span> <span class="kw">INTO</span> COMPTE (<span class="kw">ID</span>, NUMERO, SOLDE, DESCRIPTION, FK_CLIENT) <span class="kw">VALUES</span> (<span class="st">&#39;3&#39;</span>, <span class="dv">1003</span>,<span class="dv">1000</span>,<span class="st">&#39;livret A&#39;</span>,<span class="dv">2</span> );</code></pre></div>
<h2 id="gestion-des-transactions"><a name="tx"></a>Gestion des transactions</h2>
<blockquote>
<p>La solution de l'exercice est contenu dans le projet intitulé 09-SPRING-TX</p>
</blockquote>
<h3 id="les-daos">Les DAOs</h3>
<p>Modifiez le paramétrage de Spring afin d'utiliser les véritable classes d'accès aux données qui vous sont fournies.</p>
<blockquote>
<p>Notez sur un papier l'ensemble des critiques que vous souhaitez faire sur la qualité du code de ces deux DAOs.</p>
</blockquote>
<h3 id="datasource">Datasource</h3>
<p>Une bonne pratique nécessite l'usage systématique d'une <em>datasource</em> pour accéder à une base de données relationnelle.</p>
<p>Dans une configuration serveur, c'est l'environnement d'éxécution qui met à disposition cette <em>datasource</em> qui aura été paramétrée par un administrateur.</p>
<p>Dans le cas présent, nous sommes dans une application <em>standalone</em> le paramétrage d'une <em>datasource</em> doit donc se faire à la main.</p>
<p>Déclarez un bean Spring qui sera du type <code>org.springframework.jdbc.datasource.DriverManagerDataSource</code>. Ce bean sera initialisé avec les informations suivantes:</p>
<ul>
<li>url:<code>jdbc:hsqldb:hsql://localhost/DB</code></li>
<li>username=<code>SA</code></li>
<li>mot de passe: vide</li>
<li>driverClassName: <code>org.hsqldb.jdbcDriver</code></li>
</ul>
<blockquote>
<p>Vous pourrez utilisez le fichier <em>beans.xml</em> ou alors une classe de Configuration (<span class="citation">@Configuration</span> et <span class="citation">@Bean</span>)</p>
</blockquote>
<p>Une fois la <em>datasource</em> déclarée, vous l'injecterai dans les DAOs</p>
<p>Modifiez le code de vos DAO afin de récupérer la connexions à la base de données en utilisant le format suivant:</p>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java">Connection connexion = DataSourceUtils.<span class="fu">getConnection</span>(<span class="fu">getDatasource</span>());</code></pre></div>
<p>en lieu et place de</p>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java">Connection connexion = <span class="fu">getDatasource</span>().<span class="fu">getConnection</span>();</code></pre></div>
<blockquote>
<p>Cette modification est nécessaire car nous souhaitons gérer des transactions en utilisant une datasource en dehors d'un véritable serveur d'application. Elle n'est pas nécessaire si l'application est déployée dans un véritable serveur d'application dans lequel la datasource est paramétrés.</p>
</blockquote>
<h2 id="test">Test</h2>
<p>Implémentez un cas de test permettant d'appeler la méthode <code>transfert</code> qui est implémentée dans la couche de service.</p>
<p>Après une rapide analyse de cette méthode, justifiez le fait que cette dernière doit s'exécuter au sein d'une transaction pour garantir l'intégrité des données manipulées.</p>
<h2 id="un-constat">Un constat</h2>
<p>Quel est résultat du code suivant ?</p>
<pre><code>ApplicationContext ctx = new ClassPathXmlApplicationContext(&quot;beans.xml&quot;);
Banque banqueService = ctx.getBean(Banque.class);
System.out.println(banqueService.getClass().getName());</code></pre>
<p>Conclusion ?</p>
<h2 id="transaction-manager">Transaction Manager</h2>
<p>L'automatisation de gestion des transactions se fait par le biais d'un <em>transaction manager</em>. Il existe plusieurs types de Transaction Manager dans Spring, les suivants permettent de gérer des transactions locales:</p>
<ul>
<li><em>DataSourceTransactionManager</em></li>
<li><em>HibernateTransactionManager</em></li>
<li><em>JmsTransactionManager</em></li>
</ul>
<p>Le <em>JtaTransactionManager</em> permet quand à lui de piloter des transactions distribuées en utilisant le protocole XA. Son usage implique d'être dans un serveur d'application qui implémente ce protocole.</p>
<p>Dans notre cas, nous allons utiliser le <em>DataSourceTransactionManager</em>:</p>
<div class="sourceCode"><pre class="sourceCode xml"><code class="sourceCode xml"><span class="kw">&lt;?xml</span> version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;<span class="kw">?&gt;</span>
<span class="kw">&lt;beans</span><span class="ot"> xmlns=</span><span class="st">&quot;http://www.springframework.org/schema/beans&quot;</span>
<span class="ot">    xmlns:xsi=</span><span class="st">&quot;http://www.w3.org/2001/XMLSchema-instance&quot;</span><span class="ot"> xmlns:p=</span><span class="st">&quot;http://www.springframework.org/schema/p&quot;</span>
<span class="ot">    xmlns:tx=</span><span class="st">&quot;http://www.springframework.org/schema/tx&quot;</span><span class="ot"> xmlns:context=</span><span class="st">&quot;http://www.springframework.org/schema/context&quot;</span>
<span class="ot">    xsi:schemaLocation=</span><span class="st">&quot;http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd</span>
<span class="st">        http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx.xsd&quot;</span><span class="kw">&gt;</span>
    
    <span class="kw">&lt;bean</span><span class="ot"> id=</span><span class="st">&quot;txManager&quot;</span>
<span class="ot">        class=</span><span class="st">&quot;org.springframework.jdbc.datasource.DataSourceTransactionManager&quot;</span><span class="kw">&gt;</span>
        <span class="kw">&lt;property</span><span class="ot"> name=</span><span class="st">&quot;dataSource&quot;</span><span class="ot"> ref=</span><span class="st">&quot;datasource&quot;</span> <span class="kw">/&gt;</span>
    <span class="kw">&lt;/bean&gt;</span>
    
    <span class="kw">&lt;bean</span><span class="ot"> id=</span><span class="st">&quot;datasource&quot;</span>
<span class="ot">        class=</span><span class="st">&quot;org.springframework.jdbc.datasource.DriverManagerDataSource&quot;</span>
<span class="ot">        p:url=</span><span class="st">&quot;jdbc:hsqldb:hsql://localhost/DB&quot;</span><span class="ot"> p:username=</span><span class="st">&quot;SA&quot;</span><span class="ot"> p:password=</span><span class="st">&quot;&quot;</span>
<span class="ot">        p:driverClassName=</span><span class="st">&quot;org.hsqldb.jdbcDriver&quot;</span><span class="kw">&gt;</span>
    <span class="kw">&lt;/bean&gt;</span>

    <span class="kw">&lt;tx:annotation-driven</span><span class="ot"> transaction-manager=</span><span class="st">&quot;txManager&quot;</span> <span class="kw">/&gt;</span>
    
    <span class="kw">&lt;context:component-scan</span><span class="ot"> base-package=</span><span class="st">&quot;com.retengr.dao.jdbc,com.retengr.service&quot;</span> <span class="kw">/&gt;</span>

<span class="kw">&lt;/beans&gt;</span></code></pre></div>
<p>Sur un papier, écrivez le code JDBC permettant d'implémenter une transaction (<em>begin</em>, <em>commit</em> et <em>rollback</em>). Déduisez-en la raison pour quelle raison il est nécessaire d'injecter la datasource dans le transaction manager.</p>
<h2 id="transactional"><span class="citation">@Transactional</span></h2>
<p>Rajoutez l'annotation suivante sur la méthode <code>transfert</code> dans la classe <code>BanqueImpl</code>:</p>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="fu">@Transactional</span>(propagation = Propagation.<span class="fu">REQUIRED</span>, rollbackFor = RuntimeException.<span class="fu">class</span>))
    <span class="kw">public</span> <span class="dt">void</span> <span class="fu">transfer</span>(Long id1, Long id2, <span class="dt">double</span> m) {
 <span class="co">// ...</span>
 }  </code></pre></div>
<p>Quel est résultat du code suivant ?</p>
<pre><code>ApplicationContext ctx = new ClassPathXmlApplicationContext(&quot;beans.xml&quot;);
Banque banqueService = ctx.getBean(Banque.class);
System.out.println(banqueService.getClass().getName());</code></pre>
<h2 id="conclusion">Conclusion</h2>
<p>Afin de vérifiez que la gestion de la transaction est correctement effectuée, modifiez le code de la méthode <code>transfert</code></p>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java">
    <span class="fu">@Transactional</span>(propagation = Propagation.<span class="fu">REQUIRED</span>, rollbackFor = RuntimeException.<span class="fu">class</span>)<span class="co">//TechnicalError.class)</span>
    <span class="kw">public</span> <span class="dt">void</span> <span class="fu">transfer</span>(Long id1, Long id2, <span class="dt">double</span> m) {
        Compte c1 = compteDAO.<span class="fu">read</span>(id1);
        Compte c2 = compteDAO.<span class="fu">read</span>(id2);
        c1.<span class="fu">debit</span>(m);
        c2.<span class="fu">credit</span>(m);
        
        <span class="co">// On force la violation d&#39;une contrainte d&#39;intégrité dans la base de données</span>
        c2.<span class="fu">setNumero</span>(<span class="kw">null</span>);
        compteDAO.<span class="fu">update</span>(c1);
        compteDAO.<span class="fu">update</span>(c2);

    }</code></pre></div>
<ul>
<li><p>Comment proposez vous de visualiser que le <em>rollback</em> est bien fait dans la base de données ?</p></li>
<li><p>Modifiez le paramétrage de vos logs dans le fichier <code>src/main/resources/log4j.properties</code>:</p></li>
</ul>
<pre><code>### direct log messages to stdout ###
log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.Target=System.out
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%d{ABSOLUTE} %5p %c{1}:%L - %m%n

### direct messages to file hibernate.log ###
#log4j.appender.file=org.apache.log4j.FileAppender
#log4j.appender.file.File=hibernate.log
#log4j.appender.file.layout=org.apache.log4j.PatternLayout
#log4j.appender.file.layout.ConversionPattern=%d{ABSOLUTE} %5p %c{1}:%L - %m%n

### set log levels - for more verbose logging change &#39;info&#39; to &#39;debug&#39; ###

log4j.rootLogger=debug, stdout
log4j.logger.org.springframework.beans.factory=info
log4j.logger.org.springframework.jdbc.datasource.DataSourceTransactionManager=DEBUG  </code></pre>
<p>Rajoutez la dépendance suivante dans le <code>pom.xml</code></p>
<div class="sourceCode"><pre class="sourceCode xml"><code class="sourceCode xml">    <span class="kw">&lt;dependency&gt;</span>
            <span class="kw">&lt;groupId&gt;</span>log4j<span class="kw">&lt;/groupId&gt;</span>
            <span class="kw">&lt;artifactId&gt;</span>log4j<span class="kw">&lt;/artifactId&gt;</span>
            <span class="kw">&lt;version&gt;</span>1.2.17<span class="kw">&lt;/version&gt;</span>
        <span class="kw">&lt;/dependency&gt;</span></code></pre></div>
<h2 id="utilisation-des-templates"><a name="templates"></a>Utilisation des templates</h2>
<p>Les templates Spring sont des classes utilitaires qui implémentent les bonnes pratiques à votre places. Leur usage est particulièrement pratique pour implémenter une couche d'accès aux données.</p>
<p>Pour faire suite aux remarques négatives qui ont été faites précédemment sur la couche d'acès aux données que nous vous avons livrés, analysez la raison pour laquelle le code utilisant un <code>JDBCTemplate</code> est plus propre et robuste que le code fourni.</p>
<ul>
<li>Code fourni</li>
</ul>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="kw">public</span> <span class="dt">void</span> <span class="fu">update</span>(Compte c) {
 <span class="kw">try</span> {

    Connection connexion = <span class="fu">getDatasource</span>().<span class="fu">getConnection</span>();

    PreparedStatement pSt;

    pSt = connexion.<span class="fu">prepareStatement</span>(<span class="st">&quot; UPDATE COMPTE SET NUMERO = ? , SOLDE = ? WHERE ID=?&quot;</span>);
    
    pSt.<span class="fu">setString</span>(<span class="dv">1</span>, c.<span class="fu">getNumero</span>());
    pSt.<span class="fu">setDouble</span>(<span class="dv">2</span>, c.<span class="fu">getSolde</span>());
    pSt.<span class="fu">setLong</span>(<span class="dv">3</span>, c.<span class="fu">getId</span>());
    pSt.<span class="fu">executeUpdate</span>();
    System.<span class="fu">out</span>.<span class="fu">println</span>(<span class="st">&quot;Compte modifié&quot;</span>);
    
 } <span class="kw">catch</span> (SQLException e) {
    <span class="kw">throw</span> <span class="kw">new</span> RuntimeException();
 }
}</code></pre></div>
<ul>
<li>Avec JDBC Template:</li>
</ul>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="kw">private</span> <span class="dt">static</span> String SQL_UPDATE = <span class="st">&quot;UPDATE COMPTE c SET c.SOLDE=:solde, c.NUMERO=:numero, c.DESCRIPTION=:description WHERE c.id=:id&quot;</span>;

<span class="kw">private</span> Map&lt;String, Object&gt; <span class="fu">convertCompteToMap</span>(Compte c) {
        Map&lt;String, Object&gt; parameters = <span class="kw">new</span> HashMap&lt;String, Object&gt;();
        parameters.<span class="fu">put</span>(<span class="st">&quot;id&quot;</span>, c.<span class="fu">getId</span>());
        parameters.<span class="fu">put</span>(<span class="st">&quot;numero&quot;</span>, c.<span class="fu">getNumero</span>());
        parameters.<span class="fu">put</span>(<span class="st">&quot;solde&quot;</span>, c.<span class="fu">getSolde</span>());
        parameters.<span class="fu">put</span>(<span class="st">&quot;description&quot;</span>, c.<span class="fu">getLabel</span>());

        <span class="kw">return</span> parameters;

}

<span class="kw">public</span> <span class="dt">void</span> <span class="fu">update</span>(Compte c) {
    NamedParameterJdbcTemplate template = <span class="kw">new</span> <span class="fu">NamedParameterJdbcTemplate</span>(
                datasource);
    template.<span class="fu">update</span>(SQL_UPDATE, <span class="fu">convertCompteToMap</span>(c));

}</code></pre></div>
<p>Modifiez les classes DAO afin d'utiliser la classe <code>NamedParameterJdbcTemplate</code>.</p>
<p>Les classes suivantes vous sont fournies afin de vous simplifier la tâche</p>
<ul>
<li><code>CompteRowMapper</code></li>
</ul>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="kw">public</span> <span class="kw">class</span> CompteRowMapper <span class="kw">implements</span> RowMapper&lt;Compte&gt; {

    <span class="kw">public</span> Compte <span class="fu">mapRow</span>(ResultSet rs, <span class="dt">int</span> i) <span class="kw">throws</span> SQLException {
        Compte result = <span class="kw">new</span> <span class="fu">Compte</span>();
        result.<span class="fu">setId</span>(rs.<span class="fu">getLong</span>(<span class="st">&quot;ID&quot;</span>));
        result.<span class="fu">setLabel</span>(rs.<span class="fu">getString</span>(<span class="st">&quot;DESCRIPTION&quot;</span>));
        result.<span class="fu">setNumero</span>(rs.<span class="fu">getString</span>(<span class="st">&quot;NUMERO&quot;</span>));
        result.<span class="fu">setSolde</span>(rs.<span class="fu">getDouble</span>(<span class="st">&quot;SOLDE&quot;</span>));
        <span class="kw">return</span> result;
    }

}</code></pre></div>
<ul>
<li><code>ClientRowMapper</code></li>
</ul>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java">
<span class="kw">public</span> <span class="kw">class</span> ClientRowMapper <span class="kw">implements</span> RowMapper&lt;Client&gt; {

    <span class="kw">public</span> Client <span class="fu">mapRow</span>(ResultSet rs, <span class="dt">int</span> i) <span class="kw">throws</span> SQLException {
        Client result = <span class="kw">new</span> <span class="fu">Client</span>();
        result.<span class="fu">setId</span>(rs.<span class="fu">getLong</span>(<span class="st">&quot;ID&quot;</span>));
        result.<span class="fu">setNom</span>(rs.<span class="fu">getString</span>(<span class="st">&quot;NOM&quot;</span>));
        result.<span class="fu">setPrenom</span>(rs.<span class="fu">getString</span>(<span class="st">&quot;PRENOM&quot;</span>));

        <span class="kw">return</span> result;
    }

}</code></pre></div>
<h2 id="utilisation-de-jpa-hibernate"><a name="jpa"></a>Utilisation de JPA &amp; Hibernate</h2>
<blockquote>
<p>La solution de l'exercice est contenu dans le projet intitulé 09-SPRING-TX-JPA</p>
</blockquote>
<ul>
<li>Rajoutez les dépendances suivantes dans le pom.xml de maven:</li>
</ul>
<div class="sourceCode"><pre class="sourceCode xml"><code class="sourceCode xml"><span class="kw">&lt;dependency&gt;</span>
    <span class="kw">&lt;groupId&gt;</span>org.hibernate<span class="kw">&lt;/groupId&gt;</span>
    <span class="kw">&lt;artifactId&gt;</span>hibernate-entitymanager<span class="kw">&lt;/artifactId&gt;</span>
    <span class="kw">&lt;version&gt;</span>5.0.7.FINAL<span class="kw">&lt;/version&gt;</span>
<span class="kw">&lt;/dependency&gt;</span></code></pre></div>
<ul>
<li><p>Modifiez les classes <code>Compte</code> et <code>Client</code> afin de les transformer en entités persistantes en utilisant les annotations <code>@Entity</code> et <code>@Id</code>.</p></li>
<li><p>Complétez le fichier <code>beans.xml</code> en déclarant un <code>entityManagerFactory</code></p></li>
</ul>
<div class="sourceCode"><pre class="sourceCode xml"><code class="sourceCode xml">
<span class="kw">&lt;bean</span><span class="ot"> id=</span><span class="st">&quot;emf&quot;</span>
<span class="ot">    class=</span><span class="st">&quot;org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean&quot;</span><span class="kw">&gt;</span>
        <span class="kw">&lt;property</span><span class="ot"> name=</span><span class="st">&quot;persistenceProvider&quot;</span><span class="kw">&gt;</span>
            <span class="kw">&lt;bean</span><span class="ot"> class=</span><span class="st">&quot;org.hibernate.jpa.HibernatePersistenceProvider&quot;</span><span class="kw">/&gt;</span>
        <span class="kw">&lt;/property&gt;</span>

        <span class="kw">&lt;property</span><span class="ot"> name=</span><span class="st">&quot;jpaProperties&quot;</span><span class="kw">&gt;</span>
            <span class="kw">&lt;props&gt;</span>
                <span class="kw">&lt;prop</span><span class="ot"> key=</span><span class="st">&quot;hibernate.show_sql&quot;</span><span class="kw">&gt;</span>true<span class="kw">&lt;/prop&gt;</span>
            <span class="kw">&lt;/props&gt;</span>
        <span class="kw">&lt;/property&gt;</span>
        <span class="kw">&lt;property</span><span class="ot"> name=</span><span class="st">&quot;persistenceUnitName&quot;</span><span class="ot"> value=</span><span class="st">&quot;RetengrPU&quot;</span> <span class="kw">/&gt;</span>
        <span class="kw">&lt;property</span><span class="ot"> name=</span><span class="st">&quot;dataSource&quot;</span><span class="ot"> ref=</span><span class="st">&quot;datasource&quot;</span> <span class="kw">/&gt;</span>
        <span class="kw">&lt;property</span><span class="ot"> name=</span><span class="st">&quot;packagesToScan&quot;</span><span class="ot"> value=</span><span class="st">&quot;com.retengr.model&quot;</span> <span class="kw">/&gt;</span>
<span class="kw">&lt;/bean&gt;</span></code></pre></div>
<h2 id="rest"><a name="rest"></a>REST</h2>
<h2 id="présentation">Présentation</h2>
<p>Cet exercice va nous permettre de mettre en place un webservice REST de trois façon différentes:</p>
<ul>
<li>JAX-RS, le standard Java via son implémentation fournie par Jersey</li>
<li>Via SpringMVC</li>
<li>et enfin à partir de Springboot</li>
</ul>
<p>Nous utiliserons <a href="https://github.com/spring-projects/rest-shell">Rest Shell</a> afin de tester les webservices.</p>
<blockquote>
<p>La solution de cet exercice est 10-annuaireREST</p>
</blockquote>
<h3 id="jersey">Jersey</h3>
<ul>
<li><p>Créez un projet maven en utilisant l'archetype <code>maven-archetype-webapp</code>. Nommez le <code>HelloWorldREST</code></p></li>
<li><p>Rajoutez les dépendances suivantes:</p></li>
</ul>
<div class="sourceCode"><pre class="sourceCode xml"><code class="sourceCode xml">    <span class="kw">&lt;dependency&gt;</span>
            <span class="kw">&lt;groupId&gt;</span>com.sun.jersey<span class="kw">&lt;/groupId&gt;</span>
            <span class="kw">&lt;artifactId&gt;</span>jersey-server<span class="kw">&lt;/artifactId&gt;</span>
            <span class="kw">&lt;version&gt;</span>1.8<span class="kw">&lt;/version&gt;</span>
    <span class="kw">&lt;/dependency&gt;</span>

    <span class="kw">&lt;dependency&gt;</span>
        <span class="kw">&lt;groupId&gt;</span>com.sun.jersey<span class="kw">&lt;/groupId&gt;</span>
        <span class="kw">&lt;artifactId&gt;</span>jersey-json<span class="kw">&lt;/artifactId&gt;</span>
        <span class="kw">&lt;version&gt;</span>1.8<span class="kw">&lt;/version&gt;</span>
    <span class="kw">&lt;/dependency&gt;</span></code></pre></div>
<ul>
<li>Créez le répertoire <code>src/main/java</code></li>
<li>Rafraichissez le projet Eclipse afin que ce répertoire soit maintenant pris en compte</li>
<li>Créez une classe <code>Personne</code> qui a deux attributs: <code>nom</code> et <code>prenom</code></li>
<li><p>Créez une classe <code>Annuaire</code>. La classe annuaire possèdera les méthodes suivantes:</p>
<ul>
<li><code>list</code>: retourne la liste des personnes qu'elle stocke dans une <em>map</em></li>
<li><code>find</code>: recherche l'objet associé à la clé correspondant au paramètre qui lui est passé</li>
<li><code>add</code>: prend une <code>Personnne</code> en paramètre et l'ajoute à la <em>map</em></li>
</ul></li>
<li><p>En utilisant la documentation de <a href="http://www.oracle.com/technetwork/articles/java/jaxrs20-1929352.html">JAX-RS</a>, mappez la classe <code>Annuaire</code> afin de la rendre accessible au travers d'un webservice REST</p></li>
<li><p>Afin de pouvoir déployer facilement notre <em>war</em>, nous allons utiliser un <a href="https://tomcat.apache.org/maven-plugin-2.2/tomcat7-maven-plugin/plugin-info.html">plugin tomcat dans maven</a>. Modifiez votre <code>pom.xml</code>afin de pouvoir l'utiliser. Vous Créerez pour cela une option d'exécution dans eclipse:</p>
<ul>
<li>Dans Eclipse, &quot;right-click project&quot;</li>
<li>Run As &gt; Maven build... (PAS &quot;Maven build&quot;)</li>
<li>Dans le champs &quot;Goals&quot;, saisissez &quot;tomcat7:run&quot;</li>
<li>&quot;Apply&quot;, puis &quot;Run&quot;</li>
</ul></li>
<li><p>Pourquoi est-il nécessaire de déployer le code suivant dans le fichier <code>WEB-INF/web.ml</code> pour déployer notre webservice ? A quelle adresse (endpoint) le webservice est il accessible ?</p></li>
</ul>
<div class="sourceCode"><pre class="sourceCode xml"><code class="sourceCode xml"><span class="dt">&lt;!DOCTYPE </span>web-app PUBLIC
 &quot;-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN&quot;
 &quot;http://java.sun.com/dtd/web-app_2_3.dtd&quot; <span class="dt">&gt;</span>

<span class="kw">&lt;web-app&gt;</span>
  <span class="kw">&lt;display-name&gt;</span>Archetype Created Web Application<span class="kw">&lt;/display-name&gt;</span>
<span class="kw">&lt;servlet&gt;</span>
        <span class="kw">&lt;servlet-name&gt;</span>Servlet JERSEY<span class="kw">&lt;/servlet-name&gt;</span>
        <span class="kw">&lt;servlet-class&gt;</span>
                     com.sun.jersey.spi.container.servlet.ServletContainer
                <span class="kw">&lt;/servlet-class&gt;</span>
        <span class="kw">&lt;init-param&gt;</span>
             <span class="kw">&lt;param-name&gt;</span>com.sun.jersey.config.property.packages<span class="kw">&lt;/param-name&gt;</span>
             <span class="kw">&lt;param-value&gt;</span>com.rtgr.rest<span class="kw">&lt;/param-value&gt;</span>
        <span class="kw">&lt;/init-param&gt;</span>
        <span class="kw">&lt;init-param&gt;</span>
            <span class="kw">&lt;param-name&gt;</span>com.sun.jersey.api.json.POJOMappingFeature<span class="kw">&lt;/param-name&gt;</span>
            <span class="kw">&lt;param-value&gt;</span>true<span class="kw">&lt;/param-value&gt;</span>
        <span class="kw">&lt;/init-param&gt;</span>
        <span class="kw">&lt;load-on-startup&gt;</span>1<span class="kw">&lt;/load-on-startup&gt;</span>
    <span class="kw">&lt;/servlet&gt;</span>

    <span class="kw">&lt;servlet-mapping&gt;</span>
        <span class="kw">&lt;servlet-name&gt;</span>jersey-serlvet<span class="kw">&lt;/servlet-name&gt;</span>
        <span class="kw">&lt;url-pattern&gt;</span>/rest/*<span class="kw">&lt;/url-pattern&gt;</span>
    <span class="kw">&lt;/servlet-mapping&gt;</span>

<span class="kw">&lt;/web-app&gt;</span></code></pre></div>
<h2 id="springboot---premiers-pas"><a name="springboot"></a>Springboot - Premiers pas</h2>
<blockquote>
<p>La solution de cet exercice est 12-SPRINGBOOT-BANQUE</p>
</blockquote>
<h3 id="objectif">Objectif</h3>
<p>Transformer notre application bancaire ainsi que le webservice pour fonctionner avec Spring Boot</p>
<h3 id="préparation-du-projet">Préparation du projet</h3>
<p>En utilisant le <a href="https://start.spring.io">starter</a> de Spring Boot, créez un projet utilsiant les modules suivants:</p>
<ul>
<li>WEB</li>
<li>JPA</li>
</ul>
<p>Le starter va vous générer un projet maven avec les dépendances recquises, qu'il vous suffira d'importer dans Eclipse.</p>
<h3 id="la-base-de-données">La base de données</h3>
<p>Démarrez l'application Spring Boot. L'erreur suivante doit s'afficher:</p>
<pre class="shell"><code>***************************
APPLICATION FAILED TO START
***************************

Description:

Cannot determine embedded database driver class for database type NONE

Action:

If you want an embedded database please put a supported one on the classpath. If you have database settings to be loaded from a particular profile you may need to active it (no profiles are currently active).
</code></pre>
<p>Justifiez cette erreur, puis rajoutez la dépendance suivante dans le <code>pom.xml</code></p>
<h3 id="application-bancaire-et-spring-boot">Application bancaire et Spring Boot</h3>
<h3 id="réutilisation-de-lexistant">Réutilisation de l'existant</h3>
<p>Récupérez les packages <em>dao</em> et <em>service</em> que vous avez implémenté dans les exercices précédents. Nous allons maintenant déployer notre webservice dans Spring Boot. Pour cela nous pouvons l'implémenter en utilisant Spring MVC ou bien JAXRS (Jersey)</p>
<blockquote>
<p>Si vous le souhaitez, vous pouvez n'implémenter que la couche service qui utilisera directement l'<em>entityManager</em>, vous affranchissant ainsi de la mise en oeuvre d'un DAO.</p>
</blockquote>
<h3 id="création-de-banquews">Création de BanqueWS</h3>
<p>En vous inspirant du code qui suit, vous créerez un webservice REST <code>com.retengr.rest.BanqueWS</code> qui vous permettra de récupérer la liste des comptes, mais aussi de faire un transfer.</p>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="fu">@RestController</span>
<span class="kw">public</span> <span class="kw">class</span> GreetingController {

    <span class="kw">private</span> <span class="dt">static</span> <span class="dt">final</span> String template = <span class="st">&quot;Hello, %s!&quot;</span>;
    <span class="kw">private</span> <span class="dt">final</span> AtomicLong counter = <span class="kw">new</span> AtomicLong();

    <span class="fu">@RequestMapping</span>(method = RequestMethod.<span class="fu">GET</span>,value=<span class="st">&quot;/greeting&quot;</span>)
    <span class="kw">public</span> Greeting <span class="fu">greeting</span>(<span class="fu">@RequestParam</span>(value=<span class="st">&quot;name&quot;</span>, defaultValue=<span class="st">&quot;World&quot;</span>) String name) {
        <span class="kw">return</span> <span class="kw">new</span> <span class="fu">Greeting</span>(counter.<span class="fu">incrementAndGet</span>(),
                            String<span class="fu">.format</span>(template, name));
    }


    <span class="fu">@RequestMapping</span>(method = RequestMethod.<span class="fu">GET</span>,value=<span class="st">&quot;/greeting/{name}&quot;</span>)
    <span class="kw">public</span> Greeting <span class="fu">greeting</span>(<span class="fu">@PathVariable</span> String name) {
        <span class="kw">return</span> <span class="kw">new</span> <span class="fu">Greeting</span>(<span class="st">&quot;name&quot;</span>)
    }

}</code></pre></div>
<p>Le webservice BanqueWS offrira les deux fonctionalités suivantes:</p>
<pre class="shell"><code>
# Tous les comptes, en json
GET /comptes
Accept: application/json


# Transfer de 100€ du compte 1 au compte 2
GET /transfer/1/2/100
Accept: application/json</code></pre>
<blockquote>
<p>Contrairement à Jersey, SpringMVC traite par défaut les données en entrée ou en sortie au format JSON. Spring MVC n'est pas compatible JAXRS</p>
</blockquote>
<h3 id="la-datasource">La datasource</h3>
<p>Comme nous l'avons déja évoqué précédemment, Spring Boot automatise la création d'une datasource utilisant une base de données <em>inmemory</em>. Cette solution n'est pas satisfaisante, et nous souhaitons utiliser la base de données <em>standalone</em> que nous avons utilisé jusqu'à présent. Deux approches sont ici envisageables:</p>
<ol style="list-style-type: decimal">
<li>Paramétrer la datasource existante en renseignant le fichier <code>resources/application.properties</code> avec les informations de connexion suivantes:</li>
</ol>
<pre class="init"><code># DataSource
spring.datasource.url=jdbc:hsqldb:hsql://localhost/db
spring.datasource.username=sa
spring.datasource.driverClassName=org.hsqldb.jdbcDriver</code></pre>
<ol style="list-style-type: decimal">
<li>Utiliser une classe de configuration qui déclare un bean de type datasource:</li>
</ol>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="fu">@Configuration</span>
<span class="kw">public</span> <span class="kw">class</span> Config {
  
  <span class="fu">@Bean</span>(name = <span class="st">&quot;dataSource&quot;</span>)
  <span class="kw">public</span> DataSource <span class="fu">dataSource</span>() {
    BasicDataSource datasource = <span class="kw">new</span> <span class="fu">BasicDataSource</span>();
    datasource.<span class="fu">setDriverClassName</span>(<span class="st">&quot;org.hsqldb.jdbcDriver&quot;</span>);
    datasource.<span class="fu">setUrl</span>(<span class="st">&quot;jdbc:hsqldb:hsql://localhost/db&quot;</span>);
    datasource.<span class="fu">setUsername</span>(<span class="st">&quot;sa&quot;</span>);
    <span class="kw">return</span> datasource;
  }
}</code></pre></div>
<h3 id="hibernate-entitymanager">Hibernate &amp; EntityManager</h3>
<p>Avec le paramétrage par défaut effectué par Spring Boot, hibernate regénère l'intégralité du shéma relationnel, ce qui a pour conséquence de supprimer les données qui étaient contenues dans la base de données. Modifiez ce comportement en rajoutant le paramétrage suivant dans le fichier <code>resources/application.properties</code>:</p>
<div class="sourceCode"><pre class="sourceCode ini"><code class="sourceCode ini"><span class="co"># Hibernate</span>
<span class="dt">spring.jpa.show-sql</span><span class="ot">=</span><span class="kw">true</span>
<span class="dt">spring.jpa.properties.hibernate.dialect </span><span class="ot">=</span><span class="st"> org.hibernate.dialect.HSQLDialect</span>
<span class="dt">spring.jpa.hibernate.ddl-auto</span><span class="ot">=</span><span class="st">none</span></code></pre></div>
<blockquote>
<p>Nous en profitons pour demander l'affichage des requêtes sql exécutées par Hibernate (indispensable pour débugger)</p>
</blockquote>
<h2 id="spring-batch"><a name="springbatch"></a>Spring Batch</h2>
<h3 id="objectif-1">Objectif</h3>
<p>Nous allons utiliser pring Batch afin de nettoyer un fichier de log d'un serveur web et d'en insérer les informations pertinentes dans une base de données (en mémoire).</p>
<h3 id="configuration">Configuration</h3>
<p>Nous allons utiliser Spring Boot afin de simplifier le paramétrage du l'environnement technique de l'environnement (notamment la datasource)</p>
<p>Afin de nous simplifier la tâche, nous allons nous inspirer de l'exemple mis à disposition de SPring. <a href="https://codeload.github.com/spring-guides/gs-batch-processing/zip/master">Téléchargez le</a> et importez le dans Eclipse.</p>
<h3 id="a-faire">A faire</h3>
<p>Ce <a href="https://s3-eu-west-1.amazonaws.com/com.retengr.depot/RBC-WORKSHOP/nasa2.log.zip">fichier de log</a> contenant les données qui vont être utilisées en entrée du batch. Ce fichier contient 200000 entrées. Sur le volume de données en entrée, nous souhaitons ne garder que les informations suivantes:</p>
<ul>
<li>L'adresse IP de l'utilisateur (ou le nom DNS)</li>
<li>L'URL qu'il a sollicité</li>
</ul>
<p>Parmis les lignes seules celles qui ont donné lieu à une réponse de la part du serveur (code retour commençant par 200) seront prises en compte.</p>
<p>Une fois dézippé, le fichier de log sera copié dans le répertoire <code>resources</code> de l'application.</p>
<ul>
<li>Ouvrez le fichier <code>resources/schema-all.sql</code>. Ce fichier est utilisé par la datasource afin de recréer le schéma de la base de données qui va être créée par la base (<em>inmemory</em>)</li>
</ul>
<div class="sourceCode"><pre class="sourceCode sql"><code class="sourceCode sql"><span class="kw">DROP</span> <span class="kw">TABLE</span> <span class="fu">log</span> <span class="kw">IF</span> <span class="kw">EXISTS</span>;

<span class="kw">CREATE</span> <span class="kw">TABLE</span> <span class="fu">log</span>  (
    <span class="kw">id</span> BIGINT IDENTITY <span class="kw">NOT</span> <span class="kw">NULL</span> <span class="kw">PRIMARY</span> <span class="kw">KEY</span>,
    IP <span class="dt">VARCHAR</span>(<span class="dv">60</span>),
    URL <span class="dt">VARCHAR</span>(<span class="dv">200</span>)
);</code></pre></div>
<ul>
<li>Supprimez la classe <code>Personne``, et créez une classe</code>LogItem``` qui permettra de mapper les informations contenus sur une ligne de notre fichier de log</li>
</ul>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="kw">public</span> <span class="kw">class</span> LogItem {
    <span class="kw">private</span> String ip;
    <span class="kw">private</span> String url;
    <span class="kw">private</span> String coderetour;

    <span class="co">// Informations non pertinentes qui doivent être mappées, mais qui ne seront pas utilisées ici</span>
    <span class="kw">private</span> String ELEM2; 
    <span class="kw">private</span> String ELEM3;
    <span class="kw">private</span> String ELEM4;
    <span class="kw">private</span> String ELEM1;
    <span class="kw">private</span> String ELEM7;
    <span class="co">// ...</span>
}</code></pre></div>
<ul>
<li><p>Modifiez la classe <code>BatchConfiguration</code>et adaptez les méthodes suivantes:</p>
<ul>
<li><p><code>reader()</code>: Analyse les données en entrée (attention, le séparateur est maintenatn un espace), et de le mapper sur une objet de type <code>LogItem</code></p></li>
<li><p><code>writer()</code>: à partir des propriétés d'un <code>LogItem</code>, enrichissez la table précédemmetn créée</p></li>
<li><p><code>processor</code>: Que devez vous faire ?</p></li>
</ul></li>
<li><p>Crééez une classe <code>LogItemProcessor</code> qui filtrera les <code>LogItem</code> (si la méthode <code>process</code> retourne null, le logitem ne sera pas envoyé au writer)</p></li>
<li><p>Analysez la classe <code>JobCompletionNotificationListener</code>qui sera solicitée à la fin du traitement. Adaptez son code de la façon suivante:</p></li>
</ul>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="fu">@Override</span>
    <span class="kw">public</span> <span class="dt">void</span> <span class="fu">afterJob</span>(JobExecution jobExecution) {
        <span class="kw">if</span>(jobExecution.<span class="fu">getStatus</span>() == BatchStatus.<span class="fu">COMPLETED</span>) {
            log.<span class="fu">info</span>(<span class="st">&quot;!!! JOB FINISHED! Time to verify the results&quot;</span>);
            String sql = <span class="st">&quot;SELECT count(*) FROM log&quot;</span>;

            <span class="dt">int</span> count = jdbcTemplate.<span class="fu">queryForObject</span>(
                    sql, <span class="kw">new</span> Object[] {  }, Integer.<span class="fu">class</span>);

            
            
            log.<span class="fu">info</span>(<span class="st">&quot;Found &lt;&quot;</span> + count + <span class="st">&quot;&gt; corresponding requests in the database.&quot;</span>);


        }</code></pre></div>
<h2 id="jms"><a name="jms"></a>JMS</h2>
<h3 id="objectif-2">Objectif</h3>
<p>Nous souhaitons Rajouter une fonctionalité d'audit à notre application. Cette fonctionalité consiste à tracer l'ensemble des actions d'un utilisateur ainsi que les performance (temps de traitement).</p>
<h3 id="modification-du-schéma">Modification du schéma</h3>
<ul>
<li>Utilisez le fichier <code>resources/data.sql</code> suivant:</li>
</ul>
<div class="sourceCode"><pre class="sourceCode sql"><code class="sourceCode sql"><span class="kw">DROP</span> <span class="kw">TABLE</span> COMPTE <span class="kw">if</span> <span class="kw">exists</span>;
<span class="kw">DROP</span> <span class="kw">TABLE</span> CLIENT  <span class="kw">if</span> <span class="kw">exists</span>;
<span class="kw">DROP</span> <span class="kw">TABLE</span> AUDIT_LOG  <span class="kw">if</span> <span class="kw">exists</span>;
<span class="kw">DROP</span> <span class="kw">SEQUENCE</span> hibernate_sequence  <span class="kw">if</span> <span class="kw">exists</span>;

<span class="kw">create</span> <span class="kw">sequence</span> hibernate_sequence <span class="kw">start</span> <span class="kw">with</span> <span class="dv">1</span> <span class="kw">increment</span> <span class="kw">by</span> <span class="dv">1</span>
<span class="kw">create</span> <span class="kw">table</span> audit_log (<span class="kw">id</span> bigint <span class="kw">not</span> <span class="kw">null</span>, user_id <span class="dt">varchar</span>(<span class="dv">255</span>), description <span class="dt">varchar</span>(<span class="dv">255</span>), <span class="dt">date</span> <span class="dt">date</span>, duration <span class="dt">integer</span> <span class="kw">not</span> <span class="kw">null</span>, <span class="kw">primary</span> <span class="kw">key</span> (<span class="kw">id</span>))
<span class="kw">create</span> <span class="kw">table</span> client (<span class="kw">id</span> bigint <span class="kw">not</span> <span class="kw">null</span>, nom <span class="dt">varchar</span>(<span class="dv">255</span>), prenom <span class="dt">varchar</span>(<span class="dv">255</span>), <span class="kw">primary</span> <span class="kw">key</span> (<span class="kw">id</span>))
<span class="kw">create</span> <span class="kw">table</span> compte (<span class="kw">id</span> bigint <span class="kw">not</span> <span class="kw">null</span>, description <span class="dt">varchar</span>(<span class="dv">255</span>), numero <span class="dt">varchar</span>(<span class="dv">255</span>), solde <span class="dt">double</span> <span class="kw">not</span> <span class="kw">null</span>, <span class="kw">primary</span> <span class="kw">key</span> (<span class="kw">id</span>))</code></pre></div>
<blockquote>
<p>Ce fichier est utilisé au moment de l'initialisation de la datasource par défaut de spring boot.</p>
</blockquote>
<ul>
<li>Utilisez le fichier <code>resources/data.sql</code> suivant.</li>
</ul>
<div class="sourceCode"><pre class="sourceCode sql"><code class="sourceCode sql"><span class="kw">INSERT</span> <span class="kw">INTO</span> CLIENT (<span class="kw">ID</span>, NOM, PRENOM) <span class="kw">VALUES</span> (<span class="st">&#39;1&#39;</span>, <span class="st">&#39;Zidane&#39;</span>, <span class="st">&#39;Zinedine&#39;</span> );   
<span class="kw">INSERT</span> <span class="kw">INTO</span> CLIENT (<span class="kw">ID</span>, NOM, PRENOM) <span class="kw">VALUES</span> (<span class="st">&#39;2&#39;</span>, <span class="st">&#39;Platini&#39;</span>, <span class="st">&#39;Michel&#39;</span> );
<span class="kw">INSERT</span> <span class="kw">INTO</span> CLIENT (<span class="kw">ID</span>, NOM, PRENOM) <span class="kw">VALUES</span> (<span class="st">&#39;3&#39;</span>, <span class="st">&#39;Papin&#39;</span>, <span class="st">&#39;Jean-Pierre&#39;</span> );
    
<span class="kw">INSERT</span> <span class="kw">INTO</span> COMPTE (<span class="kw">ID</span>, NUMERO, SOLDE, DESCRIPTION) <span class="kw">VALUES</span> (<span class="st">&#39;5&#39;</span>, <span class="dv">1000</span>,<span class="dv">10000</span>,<span class="st">&#39;Compte Courant&#39;</span> );
<span class="kw">INSERT</span> <span class="kw">INTO</span> COMPTE (<span class="kw">ID</span>, NUMERO, SOLDE, DESCRIPTION) <span class="kw">VALUES</span> (<span class="st">&#39;1&#39;</span>, <span class="dv">1001</span>,<span class="dv">20000</span>,<span class="st">&#39;Compte Courant&#39;</span> );
<span class="kw">INSERT</span> <span class="kw">INTO</span> COMPTE (<span class="kw">ID</span>, NUMERO, SOLDE, DESCRIPTION) <span class="kw">VALUES</span> (<span class="st">&#39;2&#39;</span>, <span class="dv">1002</span>,<span class="dv">30000</span>,<span class="st">&#39;Compte Courant&#39;</span> );
<span class="kw">INSERT</span> <span class="kw">INTO</span> COMPTE (<span class="kw">ID</span>, NUMERO, SOLDE, DESCRIPTION) <span class="kw">VALUES</span> (<span class="st">&#39;3&#39;</span>, <span class="dv">1003</span>,<span class="dv">1000</span>,<span class="st">&#39;livret A&#39;</span> );</code></pre></div>
<h3 id="jpa">JPA</h3>
<ul>
<li>Créez un nouvel objet persistent <code>com.retengr.modele.AuditLog</code>. Cet objet contiendra l'ensemble des informations d'audit (description, timestamp,userid,duree) , et sera mappé sur la table précédemment créée.</li>
<li>Modifiez l'ensemble de vos classes persistentes pour préciser à Hibernate qu'il aura la responsabilité de gérer la clé primaire des objets qu'il sauvera dans la base. On utilisera un mécanisme de séquence pour cela (cf schéma de la base précédemment créé)</li>
</ul>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="fu">@Id</span>
<span class="fu">@GeneratedValue</span>(strategy = GenerationType.<span class="fu">SEQUENCE</span>)
<span class="kw">private</span> Long id;
    </code></pre></div>
<h3 id="jms-1">JMS</h3>
<blockquote>
<p>La solution de cet exercice est 13-SPRINGBOOT-BANQUE-JMS</p>
</blockquote>
<blockquote>
<p><a href="https://s3-eu-west-1.amazonaws.com/com.retengr.depot/RBC-WORKSHOP/12-SPRINGBOOT-BANQUE.zip">Télécharger le projet de départ</a></p>
</blockquote>
<ul>
<li>Rajoutez une dépendance vers le starter <code>active-mq</code> dans le <code>pom.xml</code></li>
</ul>
<div class="sourceCode"><pre class="sourceCode xml"><code class="sourceCode xml">        <span class="kw">&lt;dependency&gt;</span>
            <span class="kw">&lt;groupId&gt;</span>org.springframework.boot<span class="kw">&lt;/groupId&gt;</span>
            <span class="kw">&lt;artifactId&gt;</span>spring-boot-starter-activemq<span class="kw">&lt;/artifactId&gt;</span>
        <span class="kw">&lt;/dependency&gt;</span></code></pre></div>
<blockquote>
<p>Afin d'activer JMS dans votre application, il est nécessaire de rajouter l'annotation <span class="citation">@EnableJms</span> sur la classe de votre main</p>
</blockquote>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java">
<span class="fu">@SpringBootApplication</span>
<span class="fu">@EnableJms</span>
<span class="kw">public</span> <span class="kw">class</span> Application {
 <span class="co">// ...</span>
}</code></pre></div>
<ul>
<li>Créez un bean spring <code>Audit</code>. Ce bean pourra être injecté dans les classes qui souhaitent l'utiliser:</li>
</ul>
<pre><code>package com.retengr.service;

import javax.jms.Queue;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jms.core.JmsMessagingTemplate;
import org.springframework.stereotype.Component;

@Component
public class AuditImpl implements Audit{
    // ...

    public void log(String msg) {
    // Send message using JMS
    }

}</code></pre>
<p>Vous vous inspirerez de cet <a href="https://github.com/spring-projects/spring-boot/tree/master/spring-boot-samples/spring-boot-sample-activemq/src/main/java/sample/activemq">exemple</a> afin de l'implémenter.</p>
<ul>
<li>Implémentez un bean Spring qui consomera le message. Quand vous aurez vérifiez que le message est bien reçu. Stockez-le dans la base de données en utilisant JPA et la classe <code>AuditLog</code> précédemment créee.</li>
</ul>
<h2 id="jmx"><a name="jmx"></a>JMX</h2>
<blockquote>
<p>La solution de cet exercice est 13-SPRINGBOOT-BANQUE-JMS</p>
</blockquote>
<h3 id="objectif-3">Objectif</h3>
<p>Nous allons mettre en place un système de gestion de profil et de droit d'accès pour notre application bancaire.</p>
<p>Pour cela, nous allons implémenter une composant d'administration MBEAN. Nous utiliserons la <a href="http://docs.oracle.com/javase/7/docs/technotes/guides/management/jconsole.html">JConsole</a> afin d'utiliser ce composant.</p>
<h3 id="gestion-du-profil">Gestion du profil</h3>
<ul>
<li><p>Rajoutez une propriété <code>onlyPositive</code>de type <code>boolean</code> dans la classe <code>BanqueImpl</code></p></li>
<li><p>Si <code>onlyPositive == true</code>, seuls les comptes ayant un solde positifs seront retournés. La requête JPQL a exécuter est <code>from Compte c where c.solde &gt; 0</code></p></li>
</ul>
<h3 id="profilemanagermbean">ProfileManagerMBean</h3>
<p>Implémentez un MBean permettant de modifier la propriété <code>onlyPositive</code> précédemment créée. La modification de la propriété du MBean donnera lieu à une entrée dans la table d'audit !</p>
<div class="sourceCode"><pre class="sourceCode java"><code class="sourceCode java"><span class="fu">@Component</span>
<span class="fu">@ManagedResource</span>(objectName = <span class="st">&quot;com.retengr:type=rbcprofile&quot;</span>, description = <span class="st">&quot;RBC Profile Bean&quot;</span>)
<span class="kw">public</span> <span class="kw">class</span> ProfileManager <span class="kw">implements</span> ProfileManagerMBean {
    <span class="co">// ???</span>
}</code></pre></div>
<h2 id="api-dadministration"><a name="api"></a>API d'administration</h2>
<p>Mettez en place une API REST permettant d'administrer votre application bancaire:</p>
<ul>
<li>Modifier le paramétrage de <code>onlyPositive</code></li>
<li>Visualiser la table d'audit</li>
</ul>
</body>
</html>


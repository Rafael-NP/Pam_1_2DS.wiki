# 5. FRAMEWORK .NET MAUI / XAMARIN (C#) 

## 5.1 O que é o .NET MAUI 
O .NET MAUI (Multi-platform App UI) é um framework multiplataforma desenvolvido pela Microsoft que permite criar aplicativos para diferentes sistemas operacionais utilizando uma única base de código. Ele utiliza principalmente a linguagem C# e o XAML para a construção das interfaces. Com o .NET MAUI, é possível desenvolver aplicativos para Android, iOS, macOS e Windows utilizando um único projeto. Dessa forma, grande parte da lógica e dos recursos da aplicação pode ser compartilhada entre as plataformas, reduzindo a necessidade de criar projetos separados para cada sistema operacional. O .NET MAUI é uma tecnologia de código aberto e representa a evolução do Xamarin.Forms, ampliando suas possibilidades para também atender ao desenvolvimento de aplicações para desktop. 

## 5.2 História do Xamarin 
O Xamarin foi uma plataforma criada para permitir o desenvolvimento de aplicativos para diferentes sistemas operacionais utilizando a linguagem C#. A tecnologia ganhou destaque por possibilitar que desenvolvedores que já utilizavam o ecossistema .NET pudessem criar aplicações móveis para Android e iOS. Posteriormente, o Xamarin foi adquirido pela Microsoft e passou a fazer parte do ecossistema .NET. Uma de suas principais tecnologias foi o Xamarin.Forms, que permitia compartilhar a construção da interface entre diferentes plataformas. Com a evolução do .NET, a Microsoft desenvolveu o .NET MAUI como sucessor do Xamarin.Forms. O objetivo foi unificar o desenvolvimento multiplataforma em um único projeto e ampliar o suporte para aplicações desktop. Atualmente, o Xamarin é considerado uma tecnologia descontinuada. O suporte oficial da Microsoft terminou em 1º de maio de 2024, sendo recomendado o uso do .NET MAUI para novos projetos e a migração das aplicações existentes. 

## 5.3 Do que o .NET MAUI é composto 

### 5.3.1 C# 
O C# é a principal linguagem utilizada no desenvolvimento de aplicações com .NET MAUI. É uma linguagem de programação orientada a objetos desenvolvida pela Microsoft. No .NET MAUI, o C# pode ser utilizado para desenvolver a lógica da aplicação, controlar eventos, acessar dados, utilizar APIs e implementar funcionalidades específicas para cada plataforma. A utilização do C# também permite que desenvolvedores que já trabalham com tecnologias do ecossistema .NET aproveitem seus conhecimentos no desenvolvimento de aplicações multiplataforma. 

### 5.3.2 XAML 
O XAML (Extensible Application Markup Language) é uma linguagem utilizada para definir a interface gráfica das aplicações .NET MAUI. Com o XAML, é possível declarar elementos como botões, textos, imagens, caixas de entrada e outros componentes da interface. Dessa forma, a construção da interface pode ser separada da lógica da aplicação desenvolvida em C#. Além disso, o .NET MAUI possui recursos que facilitam o desenvolvimento e permitem visualizar alterações na interface durante a criação do aplicativo. 

### 5.3.3 .NET 
O .NET é a plataforma de desenvolvimento utilizada como base para o .NET MAUI. Ele fornece bibliotecas, ferramentas e recursos necessários para a criação das aplicações. O .NET MAUI utiliza APIs específicas de cada sistema operacional por meio de uma estrutura comum. Dessa forma, o desenvolvedor consegue utilizar recursos compartilhados e, quando necessário, acessar funcionalidades específicas do Android, iOS, macOS ou Windows. 

### 5.3.4 APIs Nativas 

Apesar de utilizar uma base de código compartilhada, o .NET MAUI também permite acessar recursos específicos de cada sistema operacional. Isso significa que uma aplicação pode utilizar funcionalidades como sensores, GPS, acelerômetro, conectividade de rede, armazenamento e outros recursos do dispositivo. Quando necessário, também é possível adicionar código específico para determinada plataforma. 

## 5.4 Plataformas Suportadas 
O .NET MAUI permite desenvolver aplicações para diferentes sistemas operacionais utilizando uma única estrutura. Entre as principais plataformas estão: 

● Android; 

● iOS; 

● macOS; 

● Windows. 

No Windows, os aplicativos utilizam o Windows UI 3 (WinUI 3). Para aplicações macOS, o .NET MAUI utiliza o Mac Catalyst, enquanto Android e iOS possuem suas próprias estruturas de integração com o .NET. 

## 5.5 Como funciona o desenvolvimento com .NET MAUI 
Uma das principais características do .NET MAUI é o sistema de projeto único. Em vez de manter projetos completamente separados para cada plataforma, o desenvolvedor pode trabalhar em um único projeto capaz de direcionar diferentes sistemas operacionais. Grande parte do código da aplicação pode ser compartilhada entre as plataformas. Porém, quando uma funcionalidade depende de características específicas de determinado sistema, o desenvolvedor pode adicionar código e recursos específicos para aquela plataforma. Dessa maneira, o .NET MAUI permite utilizar uma mesma estrutura para diferentes sistemas, mantendo a possibilidade de acessar recursos próprios de cada plataforma quando necessário. 

## 5.6 Vantagens do .NET MAUI 
Entre as principais vantagens do .NET MAUI estão: 

● Código compartilhado: grande parte da aplicação pode ser desenvolvida uma única vez e utilizada em diferentes plataformas; 

● Utilização do C#: desenvolvedores que já conhecem C# e .NET podem utilizar seus conhecimentos no desenvolvimento de aplicativos; 

● Projeto único: Android, iOS, macOS e Windows podem ser trabalhados a partir de um único projeto; 

● Acesso a recursos nativos: permite utilizar funcionalidades específicas dos sistemas operacionais quando necessário; 

● Integração com o ecossistema .NET: possui integração com ferramentas e bibliotecas da plataforma .NET; 

●  Desenvolvimento mobile e desktop: permite criar aplicações para dispositivos móveis e computadores. 

## 5.7 Conclusão 
O .NET MAUI é uma ferramenta que facilita o desenvolvimento de aplicativos para diferentes sistemas operacionais utilizando uma mesma base de código. Com C# e XAML, os desenvolvedores conseguem criar aplicações para Android, iOS, macOS e Windows. O Xamarin também foi importante para o desenvolvimento multiplataforma utilizando C#, mas atualmente não recebe mais suporte da Microsoft. O .NET MAUI surgiu como uma evolução dessa tecnologia, trazendo novas possibilidades e uma estrutura mais unificada para o desenvolvimento de aplicativos. Assim, o .NET MAUI é uma opção interessante principalmente para desenvolvedores que já trabalham com C# e com a plataforma .NET, pois permite aproveitar esses conhecimentos para criar aplicações multiplataforma.
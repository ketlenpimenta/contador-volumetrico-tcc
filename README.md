# Contador Volumétrico de Tráfego — TCC

Aplicativo web (arquivo único, sem dependências) para contagem volumétrica classificada de veículos em campo, desenvolvido para apoiar a coleta de dados do TCC de Engenharia Civil sobre os impactos da verticalização urbana no desempenho viário de eixos da região oeste de Londrina–PR.

## Como usar

1. Abra a página no celular (link do GitHub Pages abaixo) ou baixe `index.html` e abra no navegador.
2. Preencha **data**, **estação**, **sentido de circulação** e **período** (manhã ou tarde).
3. Toque em **Ir para a contagem** e depois em **Iniciar timer**.
4. Toque nos botões de categoria a cada veículo que passar: Leves, Motos, Caminhões e Ônibus.
5. Ao fim dos intervalos, toque em **Exportar planilha CSV**.

## Parâmetros de coleta embutidos no app

| Período | Janela | Intervalos |
|---|---|---|
| Manhã | 07h00 às 08h30 | 6 intervalos de 15 min |
| Tarde | 17h30 às 19h00 | 6 intervalos de 15 min |

Categorias: automóveis/leves, motocicletas, caminhões e ônibus.
Estações disponíveis: Estação 1 (R. Pref. Faria Lima), Estação 2 (Av. Ayrton Senna da Silva), Estação 3 (Av. da Maratona) e Estação 4 (Av. José Alves Nunes).

## Arquivo exportado

CSV com separador `;` e codificação UTF-8 com BOM (abre direto no Excel). O cabeçalho registra projeto, data, estação, sentido e turno, seguido da tabela por intervalo com as colunas: intervalo, leves, motocicletas, caminhões, ônibus e total bruto.

## Observações

- Os dados ficam apenas na memória do navegador: **não há salvamento automático**. Exporte o CSV antes de fechar ou recarregar a página.
- O cronômetro de cada intervalo é de 15 minutos e avança sozinho para o próximo.
- O app apenas registra contagens; não calcula nível de serviço, capacidade ou velocidade.

## Executar localmente

Não há instalação. Basta abrir o `index.html` no navegador.

## Autoria

Kétlen Pimenta — TCC de Engenharia Civil.

# Estoque+ — Controle de estoque para restaurante

Aplicativo Android feito com React Native + Expo. Os dados ficam salvos no próprio aparelho usando AsyncStorage.

## Recursos
- Cadastro livre de ingredientes, unidades, estoque atual e mínimo para alerta.
- Cadastro de receitas com vários ingredientes e quantidades por unidade vendida.
- Variações/tamanhos por receita: cadastre o mesmo produto mais de uma vez, informando por exemplo `300 g` ou `600 g`; cada variação tem seus próprios ingredientes e consumo.
- Registro de vendas com baixa automática dos ingredientes.
- Bloqueio de venda quando não há estoque suficiente.
- Entrada de estoque e avisos de reposição.
- Histórico de vendas.

## Executar no computador
1. Instale Node.js LTS.
2. Extraia o ZIP e entre na pasta `estoque-restaurante`.
3. Execute `npm install`.
4. Execute `npx expo start`.
5. Abra com Expo Go para testar.

## Gerar APK Android
É necessário ter uma conta Expo e conexão com a internet para o EAS Build:
1. `npm install -g eas-cli`
2. `eas login`
3. `eas build:configure`
4. `eas build -p android --profile preview`

O perfil `preview` está configurado para gerar APK instalável.

# Fuel Uplift Calculator — projeto Android

Este projeto incorpora a calculadora HTML numa aplicação Android nativa (WebView), sem permissões de Internet e com funcionamento offline.

## Como gerar o APK usando apenas o telemóvel

1. Crie uma conta gratuita em https://github.com, caso ainda não tenha.
2. No GitHub, crie um repositório novo (por exemplo `fuel-uplift-calculator`). Pode deixá-lo **Private**.
3. No repositório, escolha **Add file → Upload files** e carregue o conteúdo deste ZIP (extraia o ZIP no telemóvel primeiro; envie os ficheiros e pastas mantendo a estrutura).
4. Faça **Commit changes** para a branch `main`.
5. Abra o separador **Actions** do repositório. O workflow **Build Fuel Uplift APK** deverá iniciar automaticamente.
6. Quando terminar com um visto verde, abra a execução, desça até **Artifacts** e descarregue `Fuel-Uplift-Calculator-APK`.
7. Extraia o ZIP do artifact. O ficheiro `app-debug.apk` é o instalador. Abra-o no telemóvel e permita a instalação desta origem, se o Android pedir.

Se o workflow não iniciar automaticamente: Actions → Build Fuel Uplift APK → Run workflow.

## Notas
- APK de depuração (debug), adequado para instalação pessoal e testes; não é publicado na Play Store.
- A aplicação não pede acesso à Internet e a calculadora funciona offline.
- Antes de utilização operacional, valide os cálculos de forma independente e siga os procedimentos aprovados da companhia.


Ícone da aplicação: calculadora com avião e referência visual a combustível.

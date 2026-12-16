# Meu Dinheiro Organizado

Aplicativo Android em Kotlin + Jetpack Compose para organização financeira pessoal.

## Estado do projeto
Este é um projeto inicial (MVP), ainda não pronto para publicação na Play Store.
Inclui uma tela inicial com resumo e cadastro de lançamentos em memória durante a sessão.
Ainda precisam ser implementados e testados: autenticação real, armazenamento em nuvem por usuário,
Google Play Billing, validação segura da assinatura no servidor, política de privacidade,
exclusão de conta/dados e testes de publicação.

## Abrir no Android Studio
Abra a pasta do projeto no Android Studio. O build pode exigir sincronização do Gradle e SDK Android.

## Próximas integrações
- Firebase Authentication (e-mail/senha)
- Cloud Firestore com regras por UID
- Google Play Billing para produto `pro_monthly` (R$ 9,90/mês)
- Backend para validar tokens de compra; nunca liberar PRO apenas por uma variável no app.

Não publique chaves, senhas, `google-services.json` ou credenciais privadas em repositório público.

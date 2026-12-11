# Scan Vêtement

Application Android qui embarque l'interface web Scan Vêtement dans une WebView. Aucun compte utilisateur n'est requis.

## Compilation
Le workflow GitHub Actions `.github/workflows/build-apk.yml` compile l'APK à chaque push sur `main` ou manuellement. L'APK est disponible dans les artefacts du workflow.

## Analyse IA
L'analyse photo nécessite une clé API valide auprès du fournisseur choisi dans l'application (Google Gemini, Anthropic ou OpenAI). Les appels API peuvent être payants selon le fournisseur et le modèle.

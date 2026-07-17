# ConfereTurno

Aplicativo Android nativo, gratuito e sem anúncios para comparar totais do cartão de ponto com valores informados no holerite.

## Estado desta entrega

- Versão: 0.1.0 gratuita
- Android mínimo: 8.0 (API 26)
- Android alvo: 16 (API 36)
- Idioma: português do Brasil
- Formato de entrega: APK instalável para validação e código-fonte completo

## O que o aplicativo faz

O fluxo principal tem três passos:

1. Fotografar ou importar o cartão de ponto e o holerite — ou digitar os dados.
2. Revisar todos os números reconhecidos.
3. Ver a estimativa, salvar no histórico e compartilhar um relatório em PDF.

Recursos incluídos:

- captura pela câmera;
- importação de PDF ou imagem;
- OCR local para reconhecer texto;
- modo totalmente manual;
- comparação de horas extras e horas noturnas;
- percentuais de adicional configuráveis;
- banco de horas opcional;
- estimativa opcional de DSR;
- carga mensal configurável, inclusive para contratos e escalas que não usam divisor 220;
- histórico criptografado no aparelho;
- bloqueio opcional por biometria, PIN ou senha do aparelho;
- relatório em PDF;
- exclusão individual ou total do histórico;
- tema claro e escuro com verde, amarelo, azul e branco.

## Privacidade

O APK não solicita permissão de internet. O reconhecimento dos documentos e os cálculos acontecem no aparelho.

O app não possui cadastro, anúncios ou servidor próprio. Fotos e PDFs não são gravados no histórico; apenas os dados confirmados e os resultados escolhidos pelo usuário são armazenados, de forma criptografada.

## Como instalar o APK de validação

1. Envie o arquivo `ConfereTurno-0.1.0-validacao.apk` para o celular Android.
2. Toque no arquivo.
3. Se o Android solicitar, permita temporariamente a instalação por essa fonte.
4. Conclua a instalação e abra o ConfereTurno.

Este APK é destinado à validação direta, fora da Play Store. Uma publicação oficial exigirá conta de desenvolvedor, ficha da loja, política de privacidade pública e assinatura de produção sob controle do proprietário do app.

## Como usar

Na tela inicial, escolha:

- **Fotografar documentos**: fotografe primeiro o ponto e depois o holerite.
- **Importar PDF ou imagem**: selecione arquivos já existentes no aparelho.
- **Digitar manualmente**: informe os totais sem usar documentos.

Sempre revise os campos. O OCR é apenas uma ajuda e pode errar em fotos desfocadas, tabelas complexas ou modelos de holerite desconhecidos.

Para escala 12x36 ou outra jornada especial, informe o divisor mensal e os totais previstos no contrato ou na convenção. O app não presume automaticamente uma regra coletiva.

## O que é calculado

- valor-hora: salário-base ÷ carga mensal;
- horas extras: horas confirmadas, menos banco informado, multiplicadas pelo adicional;
- adicional noturno: horas noturnas confirmadas multiplicadas pelo percentual adicional;
- DSR: somente quando ativado, usando dias úteis e repousos informados;
- diferença: estimativa total menos valores informados como pagos.

Valores monetários são calculados com precisão decimal e arredondamento explícito, sem usar `Double` na regra financeira.

## Limitações importantes

- O resultado é orientativo e não é laudo contábil, registro oficial ou parecer jurídico.
- Convenções coletivas, acordos, feriados, intervalos, redução da hora noturna e situações individuais podem mudar o cálculo.
- O leitor analisa no máximo as seis primeiras páginas de cada PDF.
- A versão atual trabalha com os totais mensais confirmados; não reconstrói automaticamente cada batida diária.
- O histórico é local e não possui backup em nuvem.

## Abrir o código no Android Studio

Pré-requisitos:

- Android Studio com suporte ao Android Gradle Plugin 8.13;
- JDK 17;
- Android SDK 36 e Build Tools 36.0.0.

Abra a pasta `ConfereTurno` no Android Studio, aguarde a sincronização e execute o módulo `app`.

Comandos de verificação:

```bash
./gradlew testDebugUnitTest
./gradlew lintDebug
./gradlew assembleDebug
```

## Estrutura técnica

- Kotlin e Jetpack Compose;
- arquitetura de estado com ViewModel e StateFlow;
- Room para o histórico local;
- Android Keystore com AES-GCM para criptografia;
- CameraX para captura;
- ML Kit Text Recognition para OCR local;
- PdfRenderer para leitura de PDF;
- PdfDocument para gerar relatórios.

# Streaming ONNX GenAI e métricas publicadas

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `onnx-streaming-metrics`
- **Purpose:** Exercitar geração com modelo ONNX GenAI real e confirmar publicação de métricas após streaming.
- **What it checks:** Com diretório de modelo real disponível, o caso consome chunks e verifica LastMetrics, tokens gerados até 8, prompt não vazio e taxa não negativa.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Onnx/OnnxGenAiKvCacheGenerator.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Onnx/OnnxGenAiKvCacheGenerator.cs)
- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/IKvCachedTextGenerator.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/IKvCachedTextGenerator.cs)
- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/GenerationMetrics.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/GenerationMetrics.cs)

## Test evidence

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/OnnxGenAiKvCacheIntegrationTests.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/OnnxGenAiKvCacheIntegrationTests.cs)

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: onnx-streaming-metrics` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && OPENCLAW_ONNX_GENAI_MODEL=/caminho/para/modelo-onnx dotnet test tests/OpenClaw.LLM.Tests/OpenClaw.Llm.Tests.csproj --filter 'FullyQualifiedName~GenerateAsync_WithRealModel_StreamsAndPublishesMetrics'
```

## Limitations

- Sem OPENCLAW_ONNX_GENAI_MODEL apontando para diretório existente, o teste retorna cedo e passa sem executar inferência.
- Requer modelo compatível e runtime ONNX GenAI nativo/dependências do backend.
- OpenClaw.Llm.Tests.csproj referencia OpenClaw.Llm, mas não referencia OpenClaw.Llm.Onnx, apesar do teste importar esse namespace; é provável falha de compilação além da declaração inválida em InferenceTests.cs.
- Os valores não são benchmark de desempenho nem avaliação de qualidade do modelo.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.

# Prompt Evaluation Framework

[![Stars](https://img.shields.io/github/stars/AI-Prompt-Development/prompt-evaluation-framework?style=for-the-badge)](https://github.com/AI-Prompt-Development/prompt-evaluation-framework/stargazers)
[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)

**Systematic methodology for measuring and improving prompt quality.**

---

## Why Evaluate Prompts?

Most teams deploy prompts without systematic testing. This leads to:
- Silent quality degradation when models are updated
- Inconsistent outputs across different inputs
- No baseline for comparing prompt versions
- Unknown failure modes in production

This framework provides structured evaluation methodologies used in production AI systems.

---

## Evaluation Dimensions

### 1. Correctness (0-100)
Does the output contain accurate information?

```python
def evaluate_correctness(output, ground_truth, model="gpt-4o"):
    prompt = f"""
    Compare the following output against the ground truth.
    Score from 0 to 100 where:
    - 100: Completely correct, all facts accurate
    - 70-99: Mostly correct with minor inaccuracies
    - 40-69: Partially correct with significant errors
    - 0-39: Mostly incorrect or misleading

    OUTPUT: {output}
    GROUND TRUTH: {ground_truth}

    Return only: {{"score": N, "reasoning": "one sentence"}}
    """
    # call LLM with prompt
    return result
```

### 2. Completeness (0-100)
Does the output address all aspects of the request?

```python
def evaluate_completeness(output, requirements):
    prompt = f"""
    Check if the output addresses all requirements.
    For each requirement, mark: covered / partial / missing

    REQUIREMENTS:
    {requirements}

    OUTPUT:
    {output}

    Return JSON: {{"score": N, "coverage": {{"req_1": "covered|partial|missing", ...}}}}
    """
```

### 3. Relevance (0-100)
Is the output focused on what was asked without unnecessary content?

### 4. Format Compliance (0-100)
Does the output match the requested format (JSON, markdown, bullet points, etc.)?

### 5. Consistency (0-100)
Does the same prompt produce consistent outputs across multiple runs?

```python
def evaluate_consistency(prompt, n_runs=5, model="gpt-4o"):
    outputs = [call_llm(prompt) for _ in range(n_runs)]
    # Compare semantic similarity between outputs
    # Score = average pairwise similarity
    return consistency_score
```

---

## Evaluation Pipeline

```python
class PromptEvaluator:
    def __init__(self, prompt, test_cases):
        self.prompt = prompt
        self.test_cases = test_cases  # list of {input, expected_output}

    def run_evaluation(self):
        results = []
        for case in self.test_cases:
            output = call_llm(self.prompt.format(**case["input"]))
            scores = {
                "correctness":    self.score_correctness(output, case["expected"]),
                "completeness":   self.score_completeness(output, case["requirements"]),
                "format":         self.score_format(output, case["expected_format"]),
                "token_count":    count_tokens(output),
            }
            results.append(scores)
        return self.aggregate(results)

    def aggregate(self, results):
        return {
            "overall_score": sum(r["correctness"] for r in results) / len(results),
            "avg_tokens":    sum(r["token_count"] for r in results) / len(results),
            "pass_rate":     sum(1 for r in results if r["correctness"] >= 70) / len(results),
        }
```

---

## A/B Testing Prompts

```python
def ab_test_prompts(prompt_a, prompt_b, test_cases, metric="correctness"):
    scores_a = evaluate_all(prompt_a, test_cases)[metric]
    scores_b = evaluate_all(prompt_b, test_cases)[metric]

    winner = "A" if scores_a > scores_b else "B"
    improvement = abs(scores_a - scores_b)

    print(f"Prompt A: {scores_a:.1f}")
    print(f"Prompt B: {scores_b:.1f}")
    print(f"Winner: Prompt {winner} (+{improvement:.1f} points)")
    return winner
```

---

## Evaluation Rubric Templates

### Factual QA Rubric

| Score | Criteria |
|---|---|
| 5 | Completely correct, well-cited, nothing missing |
| 4 | Correct with minor omissions |
| 3 | Mostly correct with one significant error |
| 2 | Partially correct, significant errors |
| 1 | Mostly incorrect |
| 0 | Completely wrong or harmful |

### Code Generation Rubric

| Criterion | Weight | Score (0-5) |
|---|---|---|
| Runs without errors | 30% | |
| Passes all test cases | 30% | |
| Code quality & readability | 20% | |
| Edge case handling | 20% | |

---

## Multilingual

**TR:** Prompt değerlendirme çerçevesi, yapay zeka çıktı kalitesini sistematik olarak ölçer ve iyileştirir.
**DE:** Das Prompt-Evaluierungsframework misst und verbessert die KI-Ausgabequalität systematisch.
**FR:** Le cadre d'évaluation des prompts mesure et améliore la qualité des sorties IA de manière systématique.
**ES:** El marco de evaluación de prompts mide y mejora la calidad de las salidas de IA sistemáticamente.
**ZH:** 提示评估框架系统地测量和提高AI输出质量。
**RU:** Фреймворк оценки промптов систематически измеряет и улучшает качество вывода ИИ.
**JA:** プロンプト評価フレームワークはAI出力品質を体系的に測定・改善します。
**KO:** 프롬프트 평가 프레임워크는 AI 출력 품질을 체계적으로 측정하고 개선합니다.

---

## License

MIT — Free to use, modify, and distribute.

### Keywords

`prompt evaluation` `LLM evaluation` `prompt testing` `AI output quality`
`prompt benchmarking` `LLM metrics` `prompt A/B testing` `AI quality assessment`
`prompt scoring` `LLM grading` `evals framework` `prompt quality metrics`
`prompt değerlendirme` `Prompt-Bewertung` `évaluation prompts` `evaluación prompts`
`提示评估框架` `оценка промптов` `プロンプト評価` `프롬프트 평가 프레임워크`

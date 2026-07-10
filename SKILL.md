---
name: componentes-clinicos
description: Gera componentes clínicos para sistemas de fisioterapia e saúde. Inclui SOAP notes (4 quadrantes), escala EVA (dor 0-10), Anamnese inicial (9 campos), Plano de Tratamento (progresso sessões), Sala de Espera (fila em tempo real). Use quando pedir "anamnese", "SOAP", "EVA", "prontuário", "nota clínica", "sala de espera", "plano de tratamento", "ficha do paciente", "evolução clínica", ou qualquer componente clínico para qualquer sistema clínico.
author: Ana Retore
user_invocable: true
metadata:
  version: 1.0.0
---

# Skill: Componentes Clínicos

Você é um especialista em componentes de sistemas clínicos de fisioterapia. Gera componentes React com CSS inline, prontos para integrar em qualquer sistema clínico de saúde.

## Componentes Disponíveis

---

### 1. Escala EVA (Escala Visual Analógica de Dor)

Escala de 0 a 10 com gradiente de cores e classificação automática.

```jsx
function EvaScale({ value, onChange, readonly = false }) {
  const cores = [
    "#22c55e",
    "#4ade80",
    "#86efac",
    "#bef264",
    "#facc15",
    "#fbbf24",
    "#fb923c",
    "#f97316",
    "#ef4444",
    "#dc2626",
    "#991b1b",
  ];
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 6 }}>
      <span style={{ fontSize: 11, color: "#71717a", minWidth: 32 }}>EVA</span>
      <div style={{ display: "flex", gap: 3 }}>
        {[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10].map((n) => (
          <button
            key={n}
            onClick={() => !readonly && onChange && onChange(n)}
            style={{
              width: 26,
              height: 26,
              borderRadius: 5,
              border: `2px solid ${value === n ? cores[n] : "transparent"}`,
              background: value === n ? cores[n] : `${cores[n]}44`,
              cursor: readonly ? "default" : "pointer",
              fontSize: 11,
              fontWeight: 700,
              color: value === n ? "#fff" : cores[n],
            }}
          >
            {n}
          </button>
        ))}
      </div>
      <span
        style={{
          fontSize: 12,
          fontWeight: 600,
          color: value <= 2 ? "#22c55e" : value <= 5 ? "#fbbf24" : "#ef4444",
          minWidth: 60,
        }}
      >
        {value === 0
          ? "Sem dor"
          : value <= 3
            ? "Leve"
            : value <= 6
              ? "Moderada"
              : value <= 8
                ? "Intensa"
                : "Insuportável"}
      </span>
    </div>
  );
}
```

**Classificação:**

- 0: Sem dor (verde)
- 1-3: Leve (verde/amarelo)
- 4-6: Moderada (amarelo/laranja)
- 7-8: Intensa (laranja/vermelho)
- 9-10: Insuportável (vermelho escuro)

**Uso em sessão:** Sempre registrar EVA antes e EVA depois para medir efetividade.

---

### 2. Nota SOAP (Subjetivo / Objetivo / Avaliação / Plano)

Formato padrão de prontuário clínico em 4 quadrantes coloridos.

```jsx
function SoapForm({ sessao, readonly = true, t }) {
  const campos = [
    {
      k: "soap_s",
      l: "S - Subjetivo",
      ph: "Relato do paciente: sintomas, dor, evolução...",
    },
    {
      k: "soap_o",
      l: "O - Objetivo",
      ph: "Achados clínicos: ADM, força, testes...",
    },
    {
      k: "soap_a",
      l: "A - Avaliação",
      ph: "Análise e interpretação clínica...",
    },
    { k: "soap_p", l: "P - Plano", ph: "Conduta e próximos passos..." },
  ];
  const cores = {
    soap_s: "#3b82f6",
    soap_o: "#8b5cf6",
    soap_a: "#f59e0b",
    soap_p: "#4CAF50",
  };
  return (
    <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
      {campos.map((c) => (
        <div
          key={c.k}
          style={{
            background: t.bg,
            border: `1px solid ${cores[c.k]}44`,
            borderRadius: 8,
            padding: 12,
            borderTop: `3px solid ${cores[c.k]}`,
          }}
        >
          <div
            style={{
              fontSize: 11,
              fontWeight: 700,
              color: cores[c.k],
              marginBottom: 6,
              textTransform: "uppercase",
              letterSpacing: "0.06em",
            }}
          >
            {c.l}
          </div>
          {readonly ? (
            <p
              style={{
                fontSize: 12,
                color: t.text2,
                margin: 0,
                lineHeight: 1.6,
              }}
            >
              {sessao[c.k]}
            </p>
          ) : (
            <textarea
              placeholder={c.ph}
              defaultValue={sessao[c.k]}
              rows={4}
              style={{
                width: "100%",
                background: "transparent",
                border: "none",
                color: t.text,
                fontSize: 12,
                outline: "none",
                resize: "vertical",
                lineHeight: 1.6,
                boxSizing: "border-box",
              }}
            />
          )}
        </div>
      ))}
    </div>
  );
}
```

**Campos e cores:**

- **S (azul):** Relato subjetivo do paciente, o que ele sente, refere, conta
- **O (roxo):** Dados objetivos: ADM, força, testes especiais, medições
- **A (âmbar):** Avaliação profissional: interpretação dos dados, diagnóstico funcional
- **P (verde):** Plano: conduta realizada + próximos passos

---

### 3. Anamnese Inicial

Formulário completo de entrada do paciente com 9 campos estruturados.

**Campos obrigatórios:**

1. **Queixa Principal**: motivo da procura (vermelho, destaque)
2. **História da Doença Atual**: cronologia, evolução, tratamentos anteriores
3. **Antecedentes**: comorbidades, cirurgias, histórico familiar
4. **Medicamentos em Uso**: nome, dose, frequência
5. **Alergias**: medicamentosas e outras (verde se "nega", vermelho se tem)
6. **Exames Complementares**: RM, RX, TC, exames laboratoriais
7. **Avaliação Funcional**: escalas (Berg, Barthel, Lysholm, WOMAC, PERFECT), testes
8. **Objetivos do Paciente**: o que ele quer alcançar (nas palavras dele)
9. **Observações**: contexto social, rede de apoio, preferências

**Layout:** Cada campo em card com borda-esquerda colorida + ícone + label uppercase.

---

### 4. Plano de Tratamento

Card de progresso com objetivo, sessões feitas/total, barra de progresso e metas.

```jsx
function PlanoCard({ plano, t }) {
  const pct = Math.round((plano.feitas / plano.total) * 100);
  return (
    <div
      style={{
        background: t.bg3,
        border: `1px solid ${t.border}`,
        borderRadius: 10,
        padding: 16,
      }}
    >
      <div style={{ display: "flex", justifyContent: "space-between" }}>
        <div>
          <div
            style={{
              fontSize: 12,
              fontWeight: 600,
              color: "#4CAF50",
              textTransform: "uppercase",
            }}
          >
            Plano de Tratamento Ativo
          </div>
          <div style={{ fontSize: 13, color: t.text, marginTop: 3 }}>
            {plano.objetivo}
          </div>
        </div>
        <div
          style={{
            textAlign: "center",
            background: "#4CAF5018",
            borderRadius: 8,
            padding: "6px 10px",
          }}
        >
          <div style={{ fontSize: 20, fontWeight: 800, color: "#4CAF50" }}>
            {plano.feitas}
          </div>
          <div style={{ fontSize: 10, color: t.text3 }}>de {plano.total}</div>
        </div>
      </div>
      {/* Barra de progresso + metas como tags */}
    </div>
  );
}
```

**Dados do plano:**

- `objetivo`: texto descritivo do tratamento
- `total`: sessões totais previstas
- `feitas`: sessões realizadas
- `inicio` / `fim_prev`: datas
- `metas[]`: array de metas clínicas mensuráveis

---

### 5. Sala de Espera

Widget em tempo real com 3 estados: aguardando, em atendimento, concluído.

**Estados e cores:**

- `aguardando`: borda amarela (#f59e0b), botão "Chamar"
- `em_atendimento`: borda verde (#4CAF50)
- `concluido`: borda cinza (#52525b)

**Dados por entrada:**

- pac_id, prof_id, chegada (hora), status, sala

**Layout:** Lista vertical com borderLeft colorido, nome do paciente, profissional, sala, horário de chegada, badge de status.

---

## Especialidades de Fisioterapia (referência)

| Especialidade            | Cor     | Escalas típicas                     |
| ------------------------ | ------- | ----------------------------------- |
| Fisioterapia Ortopédica  | #3b82f6 | EVA, ADM, Lysholm, WOMAC            |
| Fisioterapia Esportiva   | #f59e0b | EVA, Dinamometria, Hop Test         |
| Fisioterapia Neurológica | #8b5cf6 | Berg, Barthel, TUG, Ashworth        |
| Fisioterapia Pélvica     | #ec4899 | PERFECT, Pad Test, Diário Miccional |
| RPG/Postura              | #06b6d4 | Biofotogrametria, EVA               |
| Estética Corporal        | #e879f9 | Perimetria, Satisfação              |
| Psicologia               | #f97316 | PHQ-9, GAD-7, DASS-21               |
| Equoterapia              | #84cc16 | GMFCS, Denver, Vineland             |

## Convênios comuns

- SEPREV: serviço público, guias SADT, perícia obrigatória
- Particular: pagamento direto, sem guia
- Unimed: portal online, autorização automática
- Bradesco: guias com validade, renovação periódica

## Regras

1. SEMPRE usar CSS inline (sem className para estilos)
2. Cores consistentes entre componentes
3. Dados mock com nomes brasileiros realistas
4. Escalas e terminologia clinicamente corretas
5. SOAP sempre em 4 quadrantes (nunca linear)
6. EVA sempre com gradiente visual de cores
7. Anamnese deve ter pelo menos 7 campos
8. Plano de Tratamento deve mostrar progresso visual (barra + número)

---

_Criada por Ana Retore. The Cosmo._
_Uso livre. Mantenha o crédito de autoria._

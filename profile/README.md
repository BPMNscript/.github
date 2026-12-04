<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-dark.svg">
    <img alt="BPMNscript" src="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-light.svg" height="64">
  </picture>
</p>

<p align="center">A programming language for executable BPMN 2.0 processes.</p>

This invoice approval is a complete BPMNscript program:

```bpmnscript
process invoice-approval {
  start ReviewStart {
    form {
      amount: number "Invoice amount"
    }
  }
  user ReviewInvoice(assignee: "demo")
  if (amount > 1000) {
    user SeniorApproval(assignee: "manager")
  } else {
    service AutoApprove(class: "com.example.invoice.AutoApproveDelegate")
  }
  end Done
}
```

It compiles to BPMN that the [Operaton](https://operaton.org/) engine deploys, with the layout generated:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BPMNscript/bpmnscript/main/docs/images/invoice-approval-dark.svg">
  <img alt="BPMN diagram compiled from the example: a start event, the user task Review Invoice, an exclusive split where amount > 1000 leads to the user task Senior Approval and the default flow to the service task Auto Approve, a join, and an end event" src="https://raw.githubusercontent.com/BPMNscript/bpmnscript/main/docs/images/invoice-approval-light.svg">
</picture>

## Measured on real-world models

Of 5,946 distinct executable models mined from GitHub, 5,630 (94.7 %) come back from the round trip equivalent to the original up to a documented set of tolerances, and their import drops nothing the engine reads.
That is a model comparison: Operaton deploys the original and the rebuild and never runs them ([corpus report](https://github.com/BPMNscript/validation/blob/main/results/corpus/report.md)).

## Repositories

| Repository                                             | What it is                                                   |
| ------------------------------------------------------ | ------------------------------------------------------------ |
| [bpmnscript](https://github.com/BPMNscript/bpmnscript) | The language, the `bpmns` compiler and the VS Code extension |
| [validation](https://github.com/BPMNscript/validation) | Compatibility tests against 8,421 existing BPMN models       |

Install the extension from the [v0.3.0 release](https://github.com/BPMNscript/bpmnscript/releases/tag/v0.3.0), or build the compiler as the [bpmnscript README](https://github.com/BPMNscript/bpmnscript#readme) describes.

## Get involved

Questions and ideas go to [Discussions](https://github.com/BPMNscript/bpmnscript/discussions).
Bugs and pull requests follow the [contributing guide](https://github.com/BPMNscript/.github/blob/main/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/BPMNscript/.github/blob/main/CODE_OF_CONDUCT.md).
All repositories are licensed under the Apache License 2.0.

## Origin

BPMNscript started as the bachelor thesis "A Domain-Specific Language for Business Process Model and Notation" at the University of Hamburg, supervised by Dr. Oliver Kopp.

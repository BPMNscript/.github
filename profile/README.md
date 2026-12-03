<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-dark.svg">
    <img alt="BPMNscript" src="https://raw.githubusercontent.com/BPMNscript/.github/main/assets/logo-lockup-on-light.svg" height="64">
  </picture>
</p>

<p align="center">Write executable business processes as text, compile them to BPMN 2.0 XML, and read existing BPMN files back as text.</p>

BPMNscript is a text language for executable BPMN 2.0 processes.
This is a complete process:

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

Compiled, it becomes a BPMN file that a graphical modeler opens and the [Operaton](https://operaton.org/) engine deploys.
The diagram layout is generated, so there are no lines to route and nothing to redo after a change.

## Measured on real-world models

The round trip imports a BPMN model as text, compiles the text back to XML, deploys both versions to Operaton, and compares the two models.
Of 5,946 distinct executable models mined from GitHub, 5,630 (94.7 %) come back equivalent to the original up to a documented set of tolerances, and their import drops nothing the engine reads.
The [corpus report](https://github.com/BPMNscript/validation/blob/main/results/corpus/report.md) has the full breakdown.

## Repositories

- [`bpmnscript`](https://github.com/BPMNscript/bpmnscript) holds the language, the `bpmns` compiler and the VS Code extension.
- [`validation`](https://github.com/BPMNscript/validation) is the evaluation harness, with the method and every measured result.

Install the VS Code extension from `vscode-bpmnscript-0.3.0.vsix` in the [v0.3.0 release](https://github.com/BPMNscript/bpmnscript/releases/tag/v0.3.0), or build the compiler from source as the [bpmnscript README](https://github.com/BPMNscript/bpmnscript#readme) describes.

## Get involved

Questions and ideas are welcome in [Discussions](https://github.com/BPMNscript/bpmnscript/discussions).
The [contributing guide](https://github.com/BPMNscript/.github/blob/main/CONTRIBUTING.md) covers bug reports, feature requests and pull requests, and everyone taking part follows the [Code of Conduct](https://github.com/BPMNscript/.github/blob/main/CODE_OF_CONDUCT.md).
All repositories are licensed under the Apache License 2.0.

## Origin

BPMNscript started as the bachelor thesis "A Domain-Specific Language for Business Process Model and Notation" at the University of Hamburg, supervised by Dr. Oliver Kopp.

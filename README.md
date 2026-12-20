# RunDelta

RunDelta is a planned tool for catching CPU inference regressions before a runtime upgrade ships. It compares two pinned ONNX Runtime versions on the same model and inputs, checks whether the outputs agree, and reports how latency changed.

## First release

- Submit a comparison through a Go API. PostgreSQL stores run state and reports.
- Run both versions on one CPU machine through a separate worker process. Record runtime versions, model and input checksums, CPU details, thread count, and warm-up settings.
- Compare outputs using configurable tolerances. Keep raw latency samples and report median and p95 latency.
- Recover an interrupted run when the worker's job lease expires. Only the worker holding the current lease can publish the report.

## First demo

Reproduce a reported ONNX Runtime CPU slowdown using its minimal model on the affected platform. Run the baseline and candidate through RunDelta and check that the report captures the regression. Repeat the baseline against itself to see how much latency varies between runs.

Interrupt a worker during a second run and verify that another worker completes it and publishes one report.

## Status

Design stage. The first implementation milestone is a single-machine benchmark runner. A CI check and a C++/MLIR runner are planned follow-ups.

## References

- [ONNX Runtime FP16 Gemm regression report](https://github.com/microsoft/onnxruntime/issues/32255)
- [ONNX Runtime profiling tools](https://onnxruntime.ai/docs/performance/tune-performance/profiling-tools.html)

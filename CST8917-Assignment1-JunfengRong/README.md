## Header
- Name: Junfeng Rong
- student number: 041176879
- course code: CST8917
- assignment title: Serverless Computing - Critical Analysis
- date: 2026-02-12

## Part 1

**Main Argument**

The central thesis of the paper is that serverless computing—particularly Functions‑as‑a‑Service (FaaS)—offers meaningful progress in cloud usability by providing automatic scaling and eliminating server management, yet simultaneously imposes architectural constraints that undermine its ability to support modern data‑intensive and distributed workloads. The authors describe this tension as “one step forward, two steps back,” meaning that while serverless advances the cloud in operational simplicity, it regresses in two critical areas: efficient data processing and distributed systems capabilities. As stated in the paper, serverless platforms “fatally restrict the ability to work efficiently with data or distributed computing resources” (PDF). This contradiction forms the foundation of the authors’ argument that current serverless offerings fall short of enabling the innovation that cloud computing should make possible.

**Key Limitations Identified**

The paper highlights five major limitations that prevent current FaaS platforms from supporting advanced workloads.

- Short function lifetimes: Functions are forcibly terminated after a fixed duration (e.g., 15 minutes in AWS Lambda), making long‑running computation and persistent state management impractical (PDF).
- Limited I/O bandwidth: FaaS instances exhibit significantly lower data throughput than local storage, causing data‑intensive tasks to become slow and costly. Experiments show Lambda achieving only “538 Mbps on average” (PDF).
- Lack of network addressability: Functions cannot directly communicate with each other; all coordination must occur through slow storage systems such as S3 or DynamoDB, resulting in latencies hundreds of times slower than direct messaging (PDF).
- No access to specialized hardware: FaaS platforms do not provide GPUs, FPGAs, or large‑memory machines, preventing workloads such as deep learning or in‑memory analytics from running efficiently.
- Vendor‑locked standard libraries: Serverless ecosystems rely heavily on proprietary cloud services, limiting the ability to build open‑source, scalable systems and discouraging innovation outside vendor‑controlled environments.


**Proposed Future Directions**

The authors argue that realizing the full potential of serverless computing requires rethinking its underlying architecture. They propose several directions for future development. First, serverless platforms must support long‑running, stateful computation without forcing developers to externalize all state to slow storage. Second, the architecture should evolve toward data‑centric execution, enabling computation to move closer to data rather than repeatedly transferring large datasets across the network. Third, serverless systems need efficient communication mechanisms, allowing functions to coordinate without relying solely on storage services. Fourth, the authors call for access to heterogeneous hardware, enabling workloads such as machine learning to benefit from GPUs and accelerators. Finally, they emphasize the importance of open, extensible ecosystems that allow researchers and developers to build new distributed systems on top of serverless platforms rather than being constrained by proprietary vendor services. Together, these directions outline a vision for a more capable and innovation‑friendly serverless future.


## Part 2

**1. Orchestration Model**

Azure Durable Functions introduces a workflow model composed of orchestrator, activity, and client functions. Orchestrators coordinate workflow steps using the Durable Task Framework, ensuring deterministic execution and reliable state transitions. Microsoft documentation explains that orchestrators “schedule activity functions and manage their execution history” (Microsoft Docs). This differs from basic FaaS, where each invocation is isolated and stateless. The paper criticizes traditional FaaS for forcing developers to “stitch functions together via slow storage systems” (PDF). Durable Functions mitigate this by providing a built‑in workflow engine that manages sequencing, retries, and parallelism without requiring developers to manually coordinate state through external storage.


**2. State Management**

Durable Functions maintain state using event sourcing, checkpointing, and deterministic replay. Each time an orchestrator awaits an activity, its progress is checkpointed to durable storage, allowing the workflow to resume even after long pauses. Microsoft states that orchestrators “replay their execution history to rebuild local state” (Microsoft Docs). This directly addresses the paper’s criticism that FaaS functions are stateless and must repeatedly write and read state from slow storage. The paper notes that statelessness forces developers to “write state out to slow storage and read it back on every call” (PDF). Durable Functions reduce this burden by embedding state transitions into the orchestration runtime, enabling long‑running, stateful workflows without manual state management.

 **3. Execution Timeouts**

Durable orchestrators avoid normal Azure Functions timeout limits because they do not run continuously. Instead, they rely on checkpointing and replay to resume execution after waiting periods. Microsoft confirms that orchestrators “are not subject to the same execution timeout limits as activity functions” (Microsoft Docs). However, activity functions still inherit the timeout restrictions of the underlying hosting plan. This partially addresses the paper’s criticism that FaaS functions have “limited lifetimes,” such as AWS Lambda’s 15‑minute cap (PDF). Durable Functions allow workflows to run for hours or days, but individual activity executions remain bounded, meaning the limitation is mitigated but not fully eliminated.


 **4. Communication Between Functions**

Durable Functions enable orchestrators to communicate with activities through scheduled tasks recorded in durable storage, and activities return results directly to the orchestrator. Additionally, orchestrators can receive external events using the WaitForExternalEvent API, enabling asynchronous communication (Microsoft Docs). Durable Entities also provide a mechanism for cross‑function communication through stateful objects (Microsoft Docs). These mechanisms partially address the paper’s criticism that FaaS functions must communicate “through slow storage intermediaries” (PDF). Although Durable Functions still rely on storage-backed event logs, the communication is structured, optimized, and abstracted by the runtime, reducing developer overhead. However, they still do not provide true direct network addressability, so the limitation is improved but not fully resolved.


 **5. Parallel Execution (Fan‑Out/Fan‑In)**

Durable Functions support parallel execution through the fan‑out/fan‑in pattern, where an orchestrator schedules multiple activity functions concurrently and waits for all results using Task.WhenAll. Microsoft documentation states that this pattern enables “highly scalable parallel workloads” within a single orchestration (Microsoft Docs). This directly responds to the paper’s concern that serverless platforms cannot efficiently support distributed computing because functions lack coordination mechanisms. The paper argues that FaaS makes it difficult for “thousands of cores to work together efficiently” (PDF). Durable Functions improve this by providing built‑in coordination for parallel tasks, though the underlying execution still relies on storage-backed orchestration rather than true distributed messaging.

## Part 3

**1. Limitations That Remain Unresolved**

Although Azure Durable Functions significantly improves the programmability of serverless workflows, two major criticisms from the paper remain unresolved or only partially addressed.

First, Durable Functions do not eliminate the reliance on storage-backed communication, which the paper identifies as a fundamental bottleneck. The authors argue that FaaS platforms force functions to communicate “through slow storage intermediaries” (PDF), resulting in high latency and limited scalability. Durable Functions improve the developer experience by abstracting this communication behind the Durable Task Framework, but the underlying mechanism still depends on Azure Storage queues, tables, and blobs. Microsoft documentation confirms that orchestrators persist state and schedule tasks using “durable storage providers” (microsoft). This means that although the model is more structured, it does not provide true low‑latency, point‑to‑point messaging. As a result, the architectural limitation highlighted in the paper persists.

Second, Durable Functions do not address the lack of hardware acceleration in serverless environments. The paper emphasizes that FaaS platforms cannot access GPUs, FPGAs, or large-memory machines, preventing workloads such as deep learning from running efficiently (PDF). Azure Durable Functions inherit this limitation because they run on the same compute infrastructure as standard Azure Functions. Microsoft’s documentation confirms that GPU-backed execution is not supported for Functions (microsoft). As a result, Durable Functions cannot support high‑performance workloads that require specialized hardware. This limitation is structural rather than conceptual, and it remains unresolved.


 **2. My Verdict**

Azure Durable Functions represent meaningful progress in serverless programmability, but they do not fully achieve the vision of serverless computing imagined by the authors of the paper. The authors argue that serverless should unlock the cloud’s “millions of cores and exabytes of data” for innovative computing (PDF). Durable Functions improve workflow orchestration, state management, and long‑running execution, addressing several practical shortcomings of first‑generation FaaS. They provide a more expressive programming model and reduce the burden of coordinating multi-step workflows.

However, these improvements operate within the constraints of the existing serverless architecture rather than transforming it. Durable Functions do not change the underlying data-shipping model, the reliance on storage-backed communication, or the absence of hardware acceleration. They offer a sophisticated abstraction layer, but the fundamental performance and architectural limitations identified in the paper remain largely intact.

Therefore, Durable Functions should be viewed as an important evolutionary enhancement—not the revolutionary shift the authors hoped for. They make serverless more usable and expressive, but they do not resolve the deep architectural issues that limit serverless computing’s ability to support data-intensive, distributed, or hardware-accelerated workloads. In this sense, Durable Functions work around the limitations rather than overcoming them.

## References
- https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-orchestrations?tabs=csharp-inproc
- https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-external-events?tabs=csharp
- https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-entities?tabs=function-based%2Cin-process%2Cpython-v2&pivots=csharp
- https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview?tabs=in-process%2Cnodejs-v3%2Cv1-model&pivots=csharp#fan-outfan-in
- https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale


## AI Disclosure Statement

I used AI tools to assist in completing this assignment. The AI was primarily used to help analyze the research paper, refine sentence clarity, and support the critical evaluation.
This page describes the step-by-step installation guide for the _sirius-incremental-refresh_ tool and for an example.

### Installation guide
This repo only contains example and measurement util projects. To try out the incremental refresh, please follow the steps below:
 1. From the _iq-sirius-integration_ repository's _v3.0.0_ barnch (https://github.com/viatra/iq-sirius-integration) import
  - _hu.bme.mit.inf.eclipse.logging.utils_
  - _org.eclipse.incquery.viewmodel_ projects into the **host eclipse**.
 1. From the _sirius-custom_ repository's _sirius-incremental-refresh_v3.1.4-custom_ branch (https://github.com/lengyela89/sirius-custom) import
  - _org.eclipse.sirius.diagram_ project into the **host eclipse**.

### Example
 1. From the https://github.com/viatra/org.eclipse.viatra.examples repository import
  - _/cps/domains/org.eclipse.viatra.examples.cps.model_
  - _/cps/domains/org.eclipse.viatra.examples.cps.deployment_
  - _/cps/domains/org.eclipse.viatra.examples.cps.traceability_ projects into the **host eclipse**.
 1. From < this > repository import
  - _/runtime/examples/cps/org.eclipse.viatra.examples.cps.sample_
  - _/runtime/examples/cps/org.eclipse.viatra.examples.cps.viewpoint_ projects into the **runtime eclipse**.
  
In the runtime, select _cps-demo_ viewpoint for the sample project, and create a _cps-diagram-demo_ diagram on the root element of one of the sample models.
In the opened editor, the diagram will be refreshed incrementally upon modifications!
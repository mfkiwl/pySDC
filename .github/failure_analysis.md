# Automated Test Failure Analysis

**Generated:** 2026-12-21T13:05:11.418842+00:00
**Workflow Run:** https://github.com/mfkiwl/pySDC/actions/runs/50803509025

## Summary

- Total Jobs: 30
- Failed Jobs: 6

## Failed Jobs

### 1. user_firedrake_tests

- **Job ID:** 156783340271
- **Started:** 2026-12-21T12:45:03Z
- **Completed:** 2026-12-21T12:48:07Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/50803509025/job/156783340271)

#### Error Details

**Error 1:**
```
2026-12-21T12:46:09.3778631Z collecting ... collected 4194 items / 4157 deselected / 37 selected
2026-12-21T12:46:09.3778879Z 
2026-12-21T12:46:11.5544407Z ../../../../repositories/pySDC/pySDC/tests/test_convergence_controllers/test_polynomial_error.py::test_polynomial_error_firedrake FAILED [  2%]
2026-12-21T12:46:11.5686777Z ../../../../repositories/pySDC/pySDC/tests/test_datatypes/test_firedrake_mesh.py::test_addition PASSED [  5%]
2026-12-21T12:46:11.5738651Z ../../../../repositories/pySDC/p
```

**Error 2:**
```
2026-12-21T12:47:49.9389407Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-1] PASSED [ 70%]
2026-12-21T12:47:52.7502218Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-12-21T12:47:52.7943039Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-21T12:47:52.8135521Z ../../
```

**Error 3:**
```
2026-12-21T12:47:52.7502218Z ../../../../repositories/pySDC/pySDC/tests/test_helpers/test_gusto_coupling.py::test_pySDC_integrator_MSSDC[False-4] PASSED [ 72%]
2026-12-21T12:47:52.7943039Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-21T12:47:52.8135521Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-21T12:47:52.8393615Z ../../../../reposi
```

**Error 4:**
```
2026-12-21T12:47:52.7943039Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[0] FAILED [ 75%]
2026-12-21T12:47:52.8135521Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-21T12:47:52.8393615Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-12-21T12:47:52.8528217Z ../../../../repositories/pySDC/pySDC/tests
```

**Error 5:**
```
2026-12-21T12:47:52.8135521Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_solve_system[3.14] FAILED [ 78%]
2026-12-21T12:47:52.8393615Z ../../../../repositories/pySDC/pySDC/tests/test_problems/test_heat_firedrake.py::test_eval_f FAILED [ 81%]
2026-12-21T12:47:52.8528217Z ../../../../repositories/pySDC/pySDC/tests/test_transfer_classes/test_firedrake_transfer.py::test_Firedrake_transfer FAILED [ 83%]
2026-12-21T12:47:52.8653428Z ../../../../repositories/py
```

### 2. project_cpu_tests_linux (PinTSimE)

- **Job ID:** 156783340304
- **Started:** 2026-12-21T12:45:03Z
- **Completed:** 2026-12-21T12:46:00Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/50803509025/job/156783340304)

#### Error Details

**Error 1:**
```
2026-12-21T12:45:44.4767582Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[4] PASSED [ 11%]
2026-12-21T12:45:44.4790803Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[5] PASSED [ 13%]
2026-12-21T12:45:44.5215598Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-21T12:45:44.5388603Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAIL
```

**Error 2:**
```
2026-12-21T12:45:44.4790803Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionBoundary[5] PASSED [ 13%]
2026-12-21T12:45:44.5215598Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-21T12:45:44.5388603Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-21T12:45:44.5544626Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e
```

**Error 3:**
```
2026-12-21T12:45:44.5215598Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-08] FAILED [ 15%]
2026-12-21T12:45:44.5388603Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-21T12:45:44.5544626Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-21T12:45:44.5699691Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

**Error 4:**
```
2026-12-21T12:45:44.5388603Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-09] FAILED [ 18%]
2026-12-21T12:45:44.5544626Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-21T12:45:44.5699691Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-11] FAILED [ 22%]
2026-12-21T12:45:44.5859680Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

**Error 5:**
```
2026-12-21T12:45:44.5544626Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-10] FAILED [ 20%]
2026-12-21T12:45:44.5699691Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-11] FAILED [ 22%]
2026-12-21T12:45:44.5859680Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOBATTO-3-1e-12] FAILED [ 25%]
2026-12-21T12:45:44.6019108Z pySDC/projects/PinTSimE/tests/test_SwitchEstimator.py::testDetectionODE[LOB
```

### 3. project_cpu_tests_linux (DAE)

- **Job ID:** 156783340777
- **Started:** 2026-12-21T12:46:10Z
- **Completed:** 2026-12-21T12:50:03Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/50803509025/job/156783340777)

#### Error Details

**Error 1:**
```
2026-12-21T12:49:56.8583101Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC[4] PASSED [ 94%]
2026-12-21T12:49:57.0310991Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC[5] PASSED [ 94%]
2026-12-21T12:49:57.2333179Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[3] FAILED [ 95%]
2026-12-21T12:49:57.4247524Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[4] FAILED [ 96%]
2026
```

**Error 2:**
```
2026-12-21T12:49:57.0310991Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC[5] PASSED [ 94%]
2026-12-21T12:49:57.2333179Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[3] FAILED [ 95%]
2026-12-21T12:49:57.4247524Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[4] FAILED [ 96%]
2026-12-21T12:49:57.6368679Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[5] FAILED [
```

**Error 3:**
```
2026-12-21T12:49:57.2333179Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[3] FAILED [ 95%]
2026-12-21T12:49:57.4247524Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[4] FAILED [ 96%]
2026-12-21T12:49:57.6368679Z pySDC/projects/DAE/tests/test_problems.py::test_DiscontinuousTestDAE_SDC_detection[5] FAILED [ 97%]
2026-12-21T12:49:57.6447699Z pySDC/projects/DAE/tests/test_problems.py::test_WSCC9_evaluation PASSED  [ 98%]
2026
```

**Error 4:**
```
2026-12-21T12:50:00.7720400Z >                           self.log(f"Located Switch at time {self.status.t_switch:.15f} is outside the range", S)
2026-12-21T12:50:00.7720858Z                                                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-21T12:50:00.7721293Z E                           TypeError: unsupported format string passed to numpy.ndarray.__format__
2026-12-21T12:50:00.7721606Z 
2026-12-21T12:50:00.7721758Z pySDC/projects/PinTSimE/switch_estimator.py:161:
```

**Error 5:**
```
2026-12-21T12:50:00.7777381Z >                           self.log(f"Located Switch at time {self.status.t_switch:.15f} is outside the range", S)
2026-12-21T12:50:00.7777979Z                                                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
2026-12-21T12:50:00.7778527Z E                           TypeError: unsupported format string passed to numpy.ndarray.__format__
2026-12-21T12:50:00.7778837Z 
2026-12-21T12:50:00.7778997Z pySDC/projects/PinTSimE/switch_estimator.py:161:
```

### 4. user_cpu_tests_linux (mpi4py, 3.11)

- **Job ID:** 156783340805
- **Started:** 2026-12-21T12:45:03Z
- **Completed:** 2026-12-21T12:45:51Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/50803509025/job/156783340805)

No specific error messages extracted. Check job logs for details.

### 5. project_cpu_tests_linux (RayleighBenard)

- **Job ID:** 156783340823
- **Started:** 2026-12-21T12:47:38Z
- **Completed:** 2026-12-21T12:48:25Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/50803509025/job/156783340823)

No specific error messages extracted. Check job logs for details.

### 6. user_cpu_tests_linux (fenics, 3.13)

- **Job ID:** 156783340858
- **Started:** 2026-12-21T12:50:44Z
- **Completed:** 2026-12-21T12:51:42Z
- **Logs:** [View Job Logs](https://github.com/mfkiwl/pySDC/actions/runs/50803509025/job/156783340858)

No specific error messages extracted. Check job logs for details.

## Recommended Actions

1. Review the error messages above
2. Check if this is a known issue in recent commits
3. Review the full logs linked above for complete context
4. Consider if this is related to:
   - Dependency updates (check recent dependency changes)
   - Environment configuration issues
   - Test infrastructure problems
   - Flaky tests that need to be fixed
5. If needed, manually investigate and apply fixes to this PR

## How to Use This PR

This PR was automatically created to help investigate test failures. You can:

- Use this PR to track the investigation
- Add commits with fixes directly to this branch
- Close this PR if the issue is resolved elsewhere
- Convert this to an issue if it needs more discussion

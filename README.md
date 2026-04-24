# jagatku

## Requirements
1. Runs on Apple silicon macos
2. Install kubectl: `brew install kubectl`
3. Install krunkit
   ```shell
   brew tap slp/krun
   brew install krunkit
   ```
4. Install colima: `brew install colima`

## Start
1. Start colima with GPU support
    ```shell
    colima start --runtime docker --vm-type krunkit
    colima model run smollm2:135M-Q4_K_M. # To download and test confiugration
    colima model serve smollm2:135M-Q4_K_M. # To serve the model via web UI
    ```

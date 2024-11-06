## UFT-8 conversion
If you're facing an issue with special characters in your custom text, consider converting them to UTF-8:
```PowerShell
$yourVarName = [System.Text.Encoding]::UTF8.GetString([System.Text.Encoding]::Default.GetBytes("Your text"))
```
## Warning messagebox
You can add a messagebox to warn users from what informations you're going to retrieve.
Add this on the top of your script:
```PowerShell
Add-Type -AssemblyName PresentationFramework # load the assembly .NET framework (to make the script able to create a message box interface)
$caption = "Title"
$messageBoxText = "Description"
$icon = [System.Windows.MessageBoxImage]::Information
$button = [System.Windows.MessageBoxButton]::OKCancel

$msgbox = [System.Windows.MessageBox]::Show($messageBoxText, $caption, $button, $icon) # Mixing all components

if ($msgbox -eq "OK") {
    # User accepted, coninue
}
else {
    # User declined, canceling the script
    exit
}
```


## Adding a step to the progress-bar
### Adding a step:
```PowerShell
$stepName = "Your Step"
Show-CustomProgressBar -CurrentStep X -TotalSteps $TotalSteps
```
(do not forget to replace X by your step number)

### Progress-bar settings to modify
Replace every X by your total amount of step
```PowerShell
$TotalSteps = X 

function Show-CustomProgressBar {
    param (
        [int]$CurrentStep,
        [int]$TotalSteps
    )
    
    $ProgressWidth = 50 
    $ProgressBar = [string]::Join('', ('o' * [math]::Round(($CurrentStep / $TotalSteps) * $ProgressWidth)))
    
    Write-Host -NoNewline "`r[$ProgressBar] $([math]::Round(($CurrentStep / $TotalSteps) * X))/X $stepName"

    if ($CurrentStep -eq $TotalSteps) {
        Write-Host ""  
    }
}
```

## Searching for a specific user/group
### Specific user or group
Add this as a new column in `$combinedData`:
```PowerShell
"Specific user" = if (Get-LocalUser -Name "Your username") {"Yes"} else {"No"}
```
```PowerShell
"Specific group" = if (Get-LocalGroup -Name "Your group name") {"Yes"} else {"No"}
```

## Finding a specific software
Add this as a new column in `$combinedData`:
```PowerShell
"Specific software" = $appsList | Where-Object { $_.DisplayName -like "* Your software name *" } | Select-Object -ExpandProperty DisplayVersion -First 1
```
**Note:** You can remove the asterisks if you're sure of your exact app name.


## Estimate CUDA cores number (Do no use for now. Probably unverified AI stuff)
```PowerShell
$gpuModel = & "nvidia-smi.exe" --query-gpu=name --format=csv,noheader # Runs nvidia-smi to retrieve GPU Model and CUDA version
$cudaCoresPerSM = 128 # Define number of cores for 40/30 series only

# Define number of SMs for each GPU model
   $gpuSMs = @{
    # 40 series
    "NVIDIA GeForce RTX 4060 Laptop GPU" = 24
    "NVIDIA GeForce RTX 4060" = 28
    "NVIDIA GeForce RTX 4060 Ti" = 34
    "NVIDIA GeForce RTX 4070" = 36
    "NVIDIA GeForce RTX 4070 Ti" = 60
    "NVIDIA GeForce RTX 4080" = 76
    "NVIDIA GeForce RTX 4090" = 128

    # 30 series
    "NVIDIA GeForce RTX 3050" = 20
    "NVIDIA GeForce RTX 3060" = 28
    "NVIDIA GeForce RTX 3060 Ti" = 38
    "NVIDIA GeForce RTX 3070" = 46
    "NVIDIA GeForce RTX 3070 Ti" = 48
    "NVIDIA GeForce RTX 3080" = 68
    "NVIDIA GeForce RTX 3080 Ti" = 80
    "NVIDIA GeForce RTX 3090" = 82
    "NVIDIA GeForce RTX 3090 Ti" = 84

    # 20 series
    "NVIDIA GeForce RTX 2060" = 30
    "NVIDIA GeForce RTX 2060 Super" = 34
    "NVIDIA GeForce RTX 2070" = 36
    "NVIDIA GeForce RTX 2070 Super" = 40
    "NVIDIA GeForce RTX 2080" = 46
    "NVIDIA GeForce RTX 2080 Super" = 48
    "NVIDIA GeForce RTX 2080 Ti" = 68
}

# Checks if the model is in the list and calculates the number of CUDA cores
$gpuModel = $gpuModel.Trim()
if ($gpuSMs.ContainsKey($gpuModel)) {
    $numberOfSMs = $gpuSMs[$gpuModel]
    $totalCudaCores = $cudaCoresPerSM * $numberOfSMs
}
```

Add these two lines to `$combinedData`:
```PowerShell
    "GPU CUDA Cores"       = if ($totalCudaCores) { $totalCudaCores } else { "N/A" }
    "GPU Cuda Enabled"     = if ($totalCudaCores) { "Yes" } else { "No" }
```


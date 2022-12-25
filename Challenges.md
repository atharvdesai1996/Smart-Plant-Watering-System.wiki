## Code Composer Studio Project

1. It was challenging to set up the FreeRtos project in code composer studio.
2. FreeRtos project from the FreeRtos folder runs properly but decoupling FreeRTOSv202112.00\FreeRTOSv202112.00\FreeRTOS\Demo\CORTEX_M4F_MSP432_LaunchPad_IAR_CCS_Keil from the FreeRtos library is difficult

### Steps to download FreeRtos library
1. Visit https://www.freertos.org/a00104.html and download latest version FreeRTOS 202112.00
2. Extract folder in your local directory
3. For FreeRtos Info - https://www.freertos.org/

### Step to open project in CCS
1. Import CORTEX_M4F_MSP432_LaunchPad_IAR_CCS_Keil project in the CCS

### Download git ignore file
1. Visit website for git ignore file https://www.toptal.com/developers/gitignore

## To factory reset MSP432:
 https://e2e.ti.com/support/microcontrollers/msp-low-power-microcontrollers-group/msp430/f/msp-low-power-microcontroller-forum/508198/msp432-error-factory-reset#:~:text=Perform%20Factory%20Reset.,debugging%20the%20blink%20LED%20example).

## GitHub Challenges

### GitHub SSH Permission denied issues
1. Check list of ssh keys using- ls ~/.ssh/
2. Add public key to github account using cat ~/.ssh/<file_name>.pub
3. Add key to gi config using ssh-add ~/.ssh/<file_name>
4. Try git clone <ssh_link>



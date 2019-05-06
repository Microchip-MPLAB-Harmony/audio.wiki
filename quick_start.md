# Audio Quick Start Guide

This Wiki provides a user a quick start guide for building their first I2S audio project in Harmony 3.

## Creating Your First Audio Application from Scratch

### Description

This tutorial provides information on how to create an audio project using [MPLAB Harmony 3](https://www.microchip.com/mplab/mplab-harmony) and the
[SAM E70 Xplained Ultra board](https://www.microchip.com/developmenttools/ProductDetails/DM320113). It starts with a blank MPLAB® project and finishes with an audio application that is a subset of the audio_tone application.

To keep the application as simple as possible, no graphics or other UI are included.  It simply outputs a 1000 Hz sine wave over the I2S interface at 48,000 samples/sec.  The sine tone is generated internally using math functions (no audio inputs).

The instructions in this tutorial assume that you have already installed following software:

* [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide) v5.15 or later
* [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers) v2.20 or later
* [MPLAB® Harmony 3 Configurator](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)

The instructions also assume that you have acquired following hardware:

- [SAM E70 Xplained Ultra Evaluation Kit -- microchipDIRECT # DM320113](https://www.microchip.com/developmenttools/ProductDetails/DM320113)
- [PIC32 Audio Codec Daughter Card -- microchipDIRECT # ac328904](https://www.microchip.com/DevelopmentTools/ProductDetails/ac328904)
- Typical 3.5 mm stereo headphones (purchased separately)

### Getting Started

To get started with this tutorial, you should:

1. Install MHC.
2. Configure hardware.
3. Run MPLABX.

#### Install MHC

To install MHC, follow the [Harmony V3 MHC installation guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki).

In addition, ensure that the MPLAB Harmony dependent repos are installed on a local hard drive and that the correct version of [MHC plug-in](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki) is installed within the MPLAB X IDE. 

#### Configuring the Hardware

**SAM E70 Xplained Ultra board**

The board is programmed via an Embedded Debugger (EDBG) interface via a USB cable, connected on one end to your computer using a USB-A plug, and to the E70 XULT board using a Micro-B plug as shown below:

![](images/e70_xult_wm8904.jpg)
 
In order to hear the audio, a codec is required.  In this example, we are using a Wolfson WM8904 codec, mounted on a daughter board that plugs into the XC32 header of the E70 XULT board.  A headphone is then plugged into the headphone jack of the daughter board.

Make sure the jumpers on headers J6-J9 are positioned as shown (towards the front of the board).

### Tutorial Steps

#### Creating a New Project

1. **Launch the MPLAB X IDE**. From the File pull-down menu, select **New Project**. This will display the New Project dialog window. 

    ![](images/mplab_new_project.jpg) 

2. **Choose Project.**  In Categories: window, Click **Microchip Embedded**.  In the Projects window, Click **32-bit MPLAB Harmony Project**.  Click **Next**. 

    ![](images/cnga_new_project_dialog.png)

    ![](images/exclamation.jpg) If **32-bit MPLAB Harmony Project** is not visible repeat software installation steps **Install MHC** above.

3. **Framework Selection.**  Set **Framework Path:** to your Harmony v3 root installation directory. This path is not set by default. You must enter the path used at installation. Select **Convert to Relative Path for Configuration**.  Click **Next**.

    ![](images/exclamation.jpg) The Launch Framework Downloader button is used to download or configure a local framework. Because you have already installed H3, this button click is not required.

    ![](images/cnga_new_project_dialog2.png)

4. **Project Settings.** The **Location:** field is set by default, it is not recommended to change this setting for this tutorial.  Set **Folder:** field to `sam_e70`. This will be the name of the MPLAB X project folder configured for SAM E70. Set **Name:** field to `new_app`. This will be the name of your application displayed in MPLAB X. Click **Next**.

    ![](images/cnga_new_project_dialog3.png)

5. **Configuration Settings.** Set **Name:** field to `sam_e70`. This will create a sam_e70 folder for configuration settings.  Select for **Device Family:** drop down, `ATSAM`. Select for **Device Filter:** `same70`. Select for **Target Device:** drop down, `ATSAME70Q21B`. Click **Finish**.

    ![](images/exclamation.jpg) **The selection of Target Device `ATSAME70Q21B` is required.** The device name will enable the listing of the supported BSP specific for this board later in this tutorial.

    ![](images/cnga_new_project_dialog4.png)

    When **Finish** is clicked, the following message may be displayed while the configuration database setup dialog is loaded.

    ![](images/cnga_launching_configurator.png)

6. **Configuration Database Setup.**  Select the following packages to load into the project:  `audio`, `core`, and `bsp`.  Deselect all other packages except `csp`.  Click **Launch**.

    ![](images/cnga_config_db_setup.png)

7. **Launching MPLAB Harmony Configurator (MHC)**. The following message will be displayed while the project is loaded into MPLAB X.

    ![](images/cnga_launching_configurator.png)

8. **Initial Project Graph**. The following will be initally displayed after a project is loaded into MPLAB X.

    ![](images/cnga_project_graph1.png)

9. **Available Components BSP.**  Expand **Board Support Packages (BSPs)**. Double-click **SAM E70 Xplained Ultra BSP** component.

    ![](images/cnga_available_components1.png)

10. **Select audio template.** In Available Components, under *Audio>Templates*, double-click on the desired codec, e.g. WM8904. Answer Yes to all questions except  the second one regarding FreeRTOS; answer No to that one.
	
	Besides instantiating all the necessary components (drivers and PLIBs), picking a base BSP plus an audio template also configures all the pins rfor that board needed by the application.

	The result will be a project graph that looks like this, after rearranging the boxes,
 
    ![](images/mhc_graph_audio.jpg) 

11.	**Configure main clock.** In the menu bar, select *Tools>Clock Configuration*.  In the Clock Diagram that pops up, set MOSCEL to Main Crystal, check the Bypass checkbox, and uncheck the RC Crystal Oscillator and Main Crystal Oscillator boxes, to make use the 12 MHz resonator on the board:

    ![](images/mhc_e70_clock.jpg) 

12.	**Configure PCK2 clock.** Also in the Clock Diagram, in the PCK2 tab of the Programmable Clock Controller section, check the On checkbox, and set CSS to MAINCLK (12 MHz).

    ![](images/mhc_e70_clock2.jpg)  

13.	**Configure peripheral clocks.** Then check the SSC checkbox in the Peripheral Clock Controller section.

    ![](images/mhc_e70_clock3.jpg)
 
14.	**Generate code.** Click on the Code button.

    ![](images/mhc_code.jpg)  

    On the next screen, click **Don’t Save**.

    ![](images/mhc_code2.jpg)  

    On the Generate Project Screen, click **Generate**:
 
    ![](images/mhc_code3.jpg)  

    This completes the MHC configuration.  The final step is to create the application code.  Exit MHC and return to the MPLAB X GUI screen by clicking on the X in the top-right corner of the window. You will be prompted:

    ![](images/save_config.png)

	Click on **Yes**.  Then you will see the dialog:

    ![](images/save_config2.png)

    Click **Save** to save as default.xml.

15. **Select compiler and debugger.** Back in MPLAB X, right-click on the Project Name and select Properties.

    ![](images/mplab_properties_audio.jpg) 

    On the next screen, select a compiler and debugger.

    ![](images/mplab_properties_audio2.jpg)  

16. **Build project.** Click on the Clean and Build Project button.
 
    You should get a BUILD SUCCESSFUL message (if not, go back and click on the Code button again).

### Adding code

Under **new_app**, expand Header Files, and open `app.h`.  Under Included Files, at around line 35, add the following line, which brings in the include files for all of the drivers and PLIBs (peripheral libraries) that were generated for your project earlier:

     #include "definitions.h" 

In the Type Definitions section, around line 51, add the following lines.  The first of the two #defines specifies the number of audio samples that will be generated at a time.  At the default rate of 48,000 samples/second (DVD quality), this represents 200 ms of audio (48000/9600).  The second #define specifies the frequency that will be generated.  Each cycle will therefore consist of 48 samples (48000/1000) and be 1 ms long.  Each buffer will contain 200 cycles.

The structure defines one sample, consisting of 16-bit data for the left channel, and 16-bit data for the right channel. 

    #define MAX_AUDIO_NUM_SAMPLES   9600    // number of samples in buffer   
    #define FREQUENCY               1000    // 1 kHz

	typedef struct          // data structure to contain one left-right sample
	{
	    // Left channel data
	    int16_t leftData;
	
	    // Right channel data
	    int16_t rightData;
	
	} DRV_I2S_DATA16;

Under Application States, around line 75, changes the `APP_STATES` enum as shown.  The application is implemented as a state machine, and this enum lists all of the states:

	typedef enum
	{
		/* Application's state machine's initial state. */
	    APP_STATE_CODEC_OPEN,
	    APP_STATE_CODEC_SET_BUFFER_HANDLER,
	    APP_STATE_CODEC_ADD_BUFFER,
	    APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE,                 
	} APP_STATES;

Under application data, around line 98, add the following struct, which defines the data associated with the codec (in this example, the WM8904):

	typedef struct
	{
	    DRV_HANDLE handle;
	    DRV_CODEC_BUFFER_HANDLE writeBufHandle1, writeBufHandle2;
	    DRV_CODEC_BUFFER_EVENT_HANDLER bufferHandler;
	    uintptr_t context;
	    uint8_t *txbufferObject1;
	    uint8_t *txbufferObject2;
	    size_t bufferSize1, bufferSize2;
	} AUDIO_CODEC_DATA;

And change the `APP_DATA` struct as follows, adding variables specifically needed by our application:

	typedef struct
	{
	    /* The application's current state */
	    APP_STATES state;    
	    uint8_t pingPong;   
	    uint32_t sampleRate;     
	    uint32_t frequency;         
	    AUDIO_CODEC_DATA codecData;      
	} APP_DATA;

Under **new_app**, expand Source Files, and open the application's main source file, `app.c`.  In the Included Files section, around line 31, add the following line:

	#include <math.h>   // for sin & M_PI

In the Global Data Definitions section, around line 56, add the lines which define the two audio buffers.  Each consists of `MAX_AUDIO_NUM_SAMPLES` (9600) number of 
the 32-bit `DRV_I2S_DATA16` structure defined earlier.  The two buffers are used in a "ping-pong" fashion; while one is being transferred to the codec via DMA, the other is being filled up again for the next 200 ms burst of audio.

    // audio buffers
    DRV_I2S_DATA16 __attribute__ ((aligned (32))) 
        App_Tone_Lookup_Table_tone1[MAX_AUDIO_NUM_SAMPLES];
    DRV_I2S_DATA16 __attribute__ ((aligned (32))) 
        App_Tone_Lookup_Table_tone2[MAX_AUDIO_NUM_SAMPLES];

In the Application Callback Functions, around line 71, add the lines to define a callback function, which is executed when the DMA has just finished transferring one buffer to the codec.  It simply changes the state of the app so that a new buffer will be sent to the DMA:

	void _codecTxBufferComplete()
	{
	    //Next State -- after the buffer complete interrupt.
	    appData.state = APP_STATE_CODEC_ADD_BUFFER;
	}

In the Application Local Functions section, around line 86, add the following function, which is used to fill one of the audio buffers to with audio samples.

`_sineTableInit` divides the `sampleRate` (e.g. 48,000) by the `frequency` (e.g. 1000) to get the number of samples for one cycle (e.g. 48). It then divides this result into the array size `maxBufferSize` to determine how many cycles can fit into the buffer (e.g. 200).

For each cycle, it calculates the angular displacement in radians for each sample, and then calls the sin function in the C math library to generate a signed value for the buffer.  When done, the function returns the size of the filled-in buffer in bytes, since if the frequency was changed, or the sampling rate, the calculated number of cycles might not completely fill the buffer.

	uint32_t _sineTableInit(DRV_I2S_DATA16* buffer, uint32_t maxBufferSize,
		uint32_t frequency, uint32_t sampleRate)
	{
	    uint32_t i,j,k, maxNumCycles;
	    uint32_t numSamplesPerCycle;
	
	    // generate sine table
	    // # of samples for one cycle, e.g. 48 for 1 kHz @ 48,000 samples/sec   
	    numSamplesPerCycle = sampleRate / frequency;
	    
	    // max # of cycles we can fit in buffer
	    maxNumCycles = maxBufferSize / numSamplesPerCycle; 
	    
	    k = 0;
	    for (j=0; j < maxNumCycles; j++)
	    {
	        for (i=0; i < numSamplesPerCycle; i++)
	        {
	            // radians = degrees × pi / 180°            
	            double radians = (M_PI*(double)(360.0/
	               (double)numSamplesPerCycle)*(double)i)/180.0;
	
	            buffer[i+k].leftData = (int16_t)(0x7FFF*sin(radians));          
	            buffer[i+k].rightData = buffer[i+k].leftData;        
	        }
	        k += numSamplesPerCycle;
	    }
	    
	    return sizeof(DRV_I2S_DATA16)*k;    // return size of filled-in buffer   
	}

In the Application Initialization and State Machine Functions, around line 123, add the following function, which initializes the `codecData` struct:

	void _audioCodecInitialize (AUDIO_CODEC_DATA* codecData)
	{
	    codecData->handle = DRV_HANDLE_INVALID;
	    codecData->context = 0;
	    codecData->bufferHandler = 
	           (DRV_CODEC_BUFFER_EVENT_HANDLER) _codecTxBufferComplete;
	    codecData->txbufferObject1 = (uint8_t *) App_Tone_Lookup_Table_tone1;
	    codecData->txbufferObject2 = (uint8_t *) App_Tone_Lookup_Table_tone2;
	    codecData->bufferSize1 = 0;
	    codecData->bufferSize2 = 0;
	}

At around line 143, change the `APP_Initialize` function as follows, to add initialization of additional variables used in this app and also to call the function to initialize the codec variables:

	void APP_Initialize ( void )
	{
	    /* TODO: Initialize your application's state machine and other
	     * parameters.
	     */   
	    appData.state = APP_STATE_CODEC_OPEN;
	         
	    _audioCodecInitialize (&appData.codecData); 
	    
	    appData.frequency = FREQUENCY;      // e.g. 1 kHz
	
	    appData.pingPong = 1;   
	}

At around line 166, replace the `APP_Tasks` function with the following lines.  This is the heart of the application, and consists of a state machine.  The codec driver is also implemented as separate state machine running in parallel.

The states perform the following functions:

`APP_STATE_CODEC_OPEN`: Wait until the codec has finished initializing, and then call the codec's `Open` function.  Assuming it returns a valid handle, call a function to get the codec's sample rate (e.g. 48,000) which will be later passed to the routine to generate the audio samples.  Then advance to the next state.

`APP_STATE_CODEC_SET_BUFFER_HANDLER`: Call a routine to tell the codec driver the name of our call back function, `_codecTxBufferComplete`, which gets called when a DMA transfer has completed.  Then fill the first buffer with sine wave data by calling `_sineTableInit`, passing it the name of the buffer, maximum buffer size, frequency, and sample rate. The `pingPong` member variable is set to 1 to indicate the first buffer is to be processed.  Then advance to the next state.

`APP_STATE_CODEC_ADD_BUFFER`: Call the codec's `BufferAddWrite` routine to add the just-filled buffer to the DMA queue, to be transferred to the codec.  Assuming the handle passed back is valid, `_sineTableInit` is immediately called again, to fill data for the second buffer while the first DMA transfer is taking place, so that when the DMA has finished, it will be ready to be sent right away.  Then the `pingPong` variable is set to 2 to indicate that is the next buffer to be processed.  Then advance to the next state.

`APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE`: The application waits here while the DMA transfer is being completed.  When done, the call back routine `_codecTxBufferComplete` will be called, which changes the state back to `APP_STATE_CODEC_ADD_BUFFER`.  Since `pingPong` is now set to 2, the second buffer will be sent to the DMA, the first buffer will be filled again, and the `pingPong` variable is set back to 1.  This cycle just continues. 

	void APP_Tasks ( void )
	{       
	    // Check the application's current state
	    switch ( appData.state )
	    {       
	        // Application's initial state 
	        case APP_STATE_CODEC_OPEN:
	        {
	            // See if codec is done initializing
	            SYS_STATUS status = DRV_CODEC_Status(sysObjdrvCodec0);
	            if (SYS_STATUS_READY == status)
	            {
	                // This means the driver can now be opened.
	                // Open the driver object to get a handle
	                appData.codecData.handle = DRV_CODEC_Open(DRV_CODEC_INDEX_0, 
	                    DRV_IO_INTENT_WRITE | DRV_IO_INTENT_EXCLUSIVE);       
	                if(appData.codecData.handle != DRV_HANDLE_INVALID)
	                {
	                    // Get sampling rate set up in MHC (e.g. 48000)
	                    appData.sampleRate =
	                        DRV_CODEC_SamplingRateGet(appData.codecData.handle);
	                       
	                    appData.state = APP_STATE_CODEC_SET_BUFFER_HANDLER;
	                }            
	            }
	        }
	        break;
	        
	        // Set a handler for the audio buffer completion event
	        case APP_STATE_CODEC_SET_BUFFER_HANDLER:
	        {         
	            DRV_CODEC_BufferEventHandlerSet(appData.codecData.handle, 
	                                            appData.codecData.bufferHandler, 
	                                            appData.codecData.context);                                 
	               
	            // Initialize the first buffer with sine wave data
	            appData.codecData.bufferSize1 = _sineTableInit(
	                (DRV_I2S_DATA16*)appData.codecData.txbufferObject1,
	                MAX_AUDIO_NUM_SAMPLES, appData.frequency,
					appData.sampleRate);
	                        
	            appData.pingPong = 1;   // indicate buffer 1 to be used first 
	    
	            appData.state = APP_STATE_CODEC_ADD_BUFFER;           
	        }
	        break;
	       
	        case APP_STATE_CODEC_ADD_BUFFER:
	        {
	            // Will ping-pong back and forth between buffer 1 and 2                      
	            if (appData.pingPong==1)
	            {
	                // hand off first buffer to DMA
	                DRV_CODEC_BufferAddWrite(appData.codecData.handle,
	                    &appData.codecData.writeBufHandle1,
	                    appData.codecData.txbufferObject1,
	                    appData.codecData.bufferSize1);
	
	                if (appData.codecData.writeBufHandle1 != 
	                    DRV_CODEC_BUFFER_HANDLE_INVALID)
	                {   
	                    // just sent buffer 1 to DMA,
	                    // so fill in buffer 2 for next time
	                    appData.codecData.bufferSize2 = _sineTableInit(
	                        (DRV_I2S_DATA16*)appData.codecData.txbufferObject2,
	                        MAX_AUDIO_NUM_SAMPLES, appData.frequency,
							appData.sampleRate);
	
	                    appData.pingPong = 2;		// switch to second buffer
	                    appData.state = APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE;
	                }               
	            }
	            else
	            {
	                // hand off second buffer to DMA                
	                DRV_CODEC_BufferAddWrite(appData.codecData.handle,
	                        &appData.codecData.writeBufHandle2, 
	                        appData.codecData.txbufferObject2,
	                        appData.codecData.bufferSize2);
	
	                if (appData.codecData.writeBufHandle2 != 
	                    DRV_CODEC_BUFFER_HANDLE_INVALID)
	                {
	                    // just sent buffer 2 to DMA,
	                    // so fill in buffer 1 for next time
	                    appData.codecData.bufferSize1 = _sineTableInit(
	                        (DRV_I2S_DATA16*)appData.codecData.txbufferObject1,
	                        MAX_AUDIO_NUM_SAMPLES, appData.frequency,
							appData.sampleRate);
	             
	                    appData.pingPong = 1;		// back to first buffer
	                    appData.state = APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE;
	                }               
	            }                       
	        }
	        break;
	
	        // Audio data Transmission under process, wait for callback
	        case APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE:
	        {
	        }
	        break;
	         
	        default:
	        {
	            /* TODO: Handle error in application's state machine. */
	        }
	        break;             
	    }
	}

After making modifications as instructed above, click on the ![](images/makeandprogram.png) icon to build the code, program the SAM E70 microcontroller and then run it.

If you have a pair of headphones connected to the WM8904 module's HP OUT jack, you should hear a 1000 Hz tone.  If you connect an oscilloscope probe to the same output, you should see a sine wave like this:

![](images/1kHz.png)  


**Discussion**

The application starts off by calling `SYS_Initialize` in the file initialization.c, to initialize the various peripherals that were selected in MHC (clocks, timer, I2C, I2S, audio codec, etc.).  Near the end of that routine, the application initialization routine `APP_Initialize` is called, where a number of variables are initialized in the structures `appData` and `appData.codecData`.

After initialization, control passes into the routine `SYS_Tasks` in tasks.c, which is just a tight while loop calling either the task routine for the code (e.g. `DRV_WM8904_Tasks`) or the one for the application (`APP_Tasks`).  Both are implemented as state machines.

Since the same tone is always being output, one could get away with using just one buffer, filling it up initially just once, and keep transferring the same contents over and over via DMA.  However with real applications this is seldom the case; rather the audio keeps changing since it will either be coming off of a live source (e.g. microphone), or internal (flash) or external (SD card or USB) storage, in which case during each DMA transfer period the next buffer to be output is being refreshed with new data.

So the ping-pong buffer case is a better model to start with in most cases.  If one cannot guarantee how fast audio might be arriving, such as when it comes in via USB from a PC, then sometimes it is necessary to have even more buffers arranged in a circular fashion, with a pointer to the buffer being filled, and another to the buffer being output.

A somewhat more elaborate version of this application is provided the in Harmony 3 audio repo as the audio_tone demonstration, which allows both the frequency and volume of the tone to be changed via a user pushbutton.










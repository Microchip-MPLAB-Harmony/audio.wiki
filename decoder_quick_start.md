# Audio Decode Quick Start Guide

This Wiki provides a user a quick start guide for building their first audio decoder project in Harmony 3.

## Creating Your First Audio Decoder Application from Scratch

### Description

This tutorial provides information on how to create an audio decoder project using  [MPLAB Harmony 3](https://www.microchip.com/mplab/mplab-harmony) and the
[SAM E70 Xplained Ultra board](https://www.microchip.com/developmenttools/ProductDetails/DM320113).  It starts with a blank MPLAB® project and finishes with an audio decoder capable of playback of a WAV encoded file located on a USB flash drive, very similar to the audio_player_basic app in the [audio repo](https://github.com/Microchip-MPLAB-Harmony/audio/tree/master/apps).

To keep the application as simple as possible, no graphics or other program controls are included.  It simply reads the statically specified file from the USB flash drive, sets up the codec sample rate, and outputs the data from the WAV file over the I2S interface at the sample rate specified in the WAV file.  The WAV file for this project will be created externally as dual channel, 16 bit data, at 16,000 Hz sample rate and will say “Hello World”.  See the Appendix "**Creating a WAV File**" for instructions on how to create this file.

The instructions in this tutorial assume that you have already installed following software:

- MPLAB® X Integrated Development Environment v5.20 or later
- MPLAB® XC32/32++ C Compiler v2.20 or later
- MPLAB® Harmony 3 Configurator

The instructions also assume that you have acquired following hardware:

- [SAM E70 Xplained Ultra Evaluation Kit -- microchipDIRECT # DM320113](https://www.microchip.com/developmenttools/ProductDetails/DM320113)
- [PIC32 Audio Codec Daughter Card -- microchipDIRECT # ac328904](https://www.microchip.com/DevelopmentTools/ProductDetails/ac328904)
- Typical 3.5 mm stereo headphones (purchased separately)
- Typical USB Jump drive (purchased separately)
- USB micro Male to USB A Female connector (purchased separately)

### Getting Started

To get started with this tutorial, you should:

1. Install MHC.
2. Configure hardware.
3. Run MPLABX.

#### Install MHC

To install MHC, follow the [Harmony V3 MHC installation guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki).

In addition, ensure that the MPLAB Harmony dependent repos are installed on a local hard drive and that the correct version of [MHC plug-in](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki) is installed within the MPLAB X IDE. 

#### Configuring the Hardware

The board is programmed via an Embedded Debugger (EDBG) interface via a USB cable, connected on one end to your computer using a USB-A plug, and to the E70 XULT board using a Micro-B plug as shown below:

![](images/e70_xult_wm8904.jpg)
 
In order to hear the audio, a codec is required.  In this example, we are using a Wolfson WM8904 codec, mounted on a daughter board that plugs into the XC32 header of the E70 XULT board.  A headphone is then plugged into the headphone jack of the daughter board.

Make sure the jumpers on headers J6-J9 are positioned as shown (closest to the headphone jack).

### Tutorial Steps

#### Creating a New Project

1. **Launch the MPLAB X IDE**. From the File pull-down menu, select **New Project**. This will display the New Project dialog window. 

    ![](images/mplab_new_project.jpg) 

2. **Choose Project.**  In Categories: window, Click **Microchip Embedded**.  In the Projects window, Click **32-bit MPLAB Harmony Project**.  Click **Next**. 

    ![](images/cnga_new_project_dialog.png)

    ![](images/exclamation.jpg)If **32-bit MPLAB Harmony Project** is not visible repeat software installation steps **Install MHC** above.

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

    ![](images/cnga_config_db_setup_decoder.png)

7. **Launching MPLAB Harmony Configurator (MHC)**. The following message will be displayed while the project is loaded into MPLAB X.

    ![](images/cnga_launching_configurator.png)

8. **Initial Project Graph**. The following will be initially displayed after a project is loaded into MPLAB X.

    ![](images/cnga_project_graph1.png)

9. **Available Components BSP.**  Expand **Board Support Packages (BSPs)**. Double-click **SAM E70 Xplained Ultra BSP** component.

    ![](images/cnga_available_components1.png)

10. **Select audio template.** In Available Components, under *Audio>Templates*, double-click on the desired codec, e.g. WM8904. Answer Yes to all questions except  the second one regarding FreeRTOS; answer No to that one.
	
	Besides instantiating all the necessary components (drivers and PLIBs), picking a base BSP plus an audio template also configures all the pins for that board needed by the application.

	The result will be a project graph that looks like this, after rearranging the boxes,
 
    ![](images/mhc_graph_audio.jpg) 

11.	**Select MSD driver.**  In Available Components, under Libraries>USB>Host Stack, double-click on the MSD Client Driver component.  Answer “Yes” to all questions.
12.	**Select the File System.** In Available Components, under Harmony>System Services, double-click on the FILE SYSTEM component.  
13.	**Connect MSD Client Driver to File System.** Right click on the diamond labeled DRV_MEDIA on the MSD Client Driver component and select Consumers>FILE SYSTEM (sys_fs).
 
    ![](images/connect_msd_to_fs.png)

	Besides instantiating all the necessary components (drivers and PLIBs), picking a base BSP, an audio template, MSD client driver, and file system also configures all the pins for that board needed by the application.
	The result will be a project graph that looks like this, after rearranging the boxes,
 
	![](images/cnga_project_graph3.png)

14. **Configure main clock.** In the menu bar, select Tools>Clock Configuration. In the Clock Diagram that pops up, set MOSCEL to Main Crystal, check the Bypass checkbox, and uncheck the RC Crystal Oscillator and Main Crystal Oscillator boxes, to make use the 12 MHz resonator on the board:

    ![](images/mhc_e70_clock.jpg) 
 
15.	**Configure PCK0 clock.**  In the PCK0 tab of the Programmable Clock Controller section, check the On checkbox, and set CSS to SLCK (32 KHz).

    ![](images/mhc_e70_clock0.png) 
 
16.	**Configure PCK2 clock.** In the PCK2 tab of the Programmable Clock Controller section, check the On checkbox, and set CSS to MAINCLK (12 MHz).

    ![](images/mhc_e70_clock2.jpg) 
 
17.	**PLLA Clock.** Verify that the PLLA Clock checkbox is selected. Check/Verify the output is 300 MHz PLLACK

    ![](images/mhc_e70_plla_clock.png) 
 
18.	**USB Clock Controller.** Verify that UPLLCK is set up to output 480 MHz and the USB Clock Controller is enabled and USBS is set to UPLLCKDIV.

    ![](images/mhc_e70_usb_clock.png) 
 
19.	**Configure peripheral clocks.** Verify that the following clocks are enabled according to their checkbox in the Peripheral Clock Controller section.

    ![](images/mhc_e70_clock3.png)
 
20.	**EFC Memory.** Select the EFC component in the Project Graph.  Verify/Set EFC “Wait States” to 6.

    ![](images/mhc_e70_efc.png)
 
21.	**File System.** Select the FILE SYSTEM component in the Project Graph.  Enable the Auto Mount feature and change the Media Type to select MSD.

    ![](images/mhc_enable_fs.png)
 
22.	**Configure Heap.**  Select the System component in the Project Graph.  Set the heap size to 1000 bytes.
 
    ![](images/mhc_configure_heap.png)

23.	**Generate code.** Click on the Code button.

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

24. **Select compiler and debugger.** Back in MPLAB X, right-click on the Project Name and select Properties.

    ![](images/mplab_properties_audio.jpg) 

    On the next screen, select a compiler and debugger.

    ![](images/mplab_properties_audio2.jpg)  

25. **Build project.** Click on the Clean and Build Project button.
 
    You should get a BUILD SUCCESSFUL message (if not, go back and click on the Code button again).

### Adding code

Under **new_app**, expand Header Files, and open `app.h`.  Under Included Files, at around line 35, add the following line, which brings in the include files for all of the drivers and PLIBs (peripheral libraries) that were generated for your project earlier:

	#include "definitions.h" 
	#include “string.h”

In the Type Definitions section, around line 50, add the following lines. The first of the two #defines specifies the number of audio samples that will be read in at a time. For a file with a sample rate of 16,000 samples/second, this represents 50 ms of audio (16000/800). The second #define specifies the size of the input buffer, in bytes, to read in or write out 800 samples.  Since each sample is 16 bits (2 bytes) and has 2 components to it, left and right, the number of samples is multiplied by 4 to obtain the buffer size.  The buffer delay loops in a state before closing and reopening the file being decoded.

The structure, `DRV_I2S_DATA16`, defines one sample consisting of 16-bit data for the left channel, and 16-bit data for the right channel.  The structure, `WAVHEADER`, defines the layout of a WAV file header.

	#define NUM_SAMPLES             800
	#define BUFFER_SIZE             4*NUM_SAMPLES  
	// Number of repetitions to wait to allow buffers to clear.
	// This could also be done more accurately using a timer.
	#define BUFFER_CLEAR_DELAY      300000  

	typedef struct          // data structure to contain one left-right sample
	{
	    // Left channel data
	    int16_t leftData;
	
	    // Right channel data
	    int16_t rightData;
	
	} DRV_I2S_DATA16;
	
	typedef struct {
	    int format;
	    int filesize;
	    int filetype;
	    int frmtchunk_marker;
	    int dataLen;
	    short type_frmt;
	    short numOfChan;
	    int samplesPerSec;
	    int bytesPerSec;
	    short blockAlign;
	    short bitsPerSample;
	    int *extra;
	    unsigned int extralen;        
	} WAVHEADER; 

Under Application States, around line 94, change the `APP_STATES` enum as shown. The application is implemented as a state machine, and this enum lists all of the valid states:

	typedef enum
	{
	    /* Application's state machine's initial state. */
	    APP_STATE_INIT,
	    APP_STATE_CODEC_OPEN,
	    APP_STATE_CODEC_SET_BUFFER_HANDLER,
	    APP_STATE_BUS_ENABLE,
	    APP_STATE_WAIT_FOR_BUS_ENABLE_COMPLETE,
	    APP_STATE_WAIT_FOR_DEVICE_ATTACH,
	    APP_STATE_OPEN_FILE,
	    APP_STATE_READ_HEADER,
	    APP_STATE_READ_DATA,
	    APP_STATE_CODEC_ADD_BUFFER,
	    APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE,
	    APP_STATE_CLOSE_FILE,
	} APP_STATES;

Under application data, around line 123, add the following struct, which defines the data associated with the codec (for this project example, the WM8904):

	typedef struct
	{
	    DRV_HANDLE handle;
	    DRV_CODEC_BUFFER_HANDLE wrBufHandle0, wrBufHandle1;
	    DRV_CODEC_BUFFER_EVENT_HANDLER bufHandler;
	    uintptr_t context;
	    uint8_t *txBufObj0;
	    uint8_t *txBufObj1;
	    size_t bufSize0, bufSize1;
	    uint8_t bufWrIdx;
	    bool lrSync;
	} AUDIO_CODEC_DATA;

And modify the `APP_DATA` struct as follows, at about line 136, adding variables specifically needed by our application:

	typedef struct
	{
	    /* The application's current state */
	    APP_STATES state;    
	    AUDIO_CODEC_DATA codecData;
	    SYS_FS_HANDLE fileHandle;
	    bool msdConnected;
	    uint32_t delay;
	} APP_DATA;

Under **new_app**, expand Source Files, and open the application's main source file, `app.c`.

In the Global Data Definitions section, around line 37, add the lines which define the one audio input buffer and two audio output buffers that will be used. Each consists of NUM_SAMPLES (800), the number of the 32-bit DRV_I2S_DATA16 structure defined earlier. The input buffer temporarily stores the data read in from the WAV file.  The two output buffers are used in a "ping-pong" fashion; while one is being transferred to the codec via DMA, the other is being filled up again from the input buffer for the next 50 ms burst of audio.  The AUDIO_CODEC_DATA struct member `bufWrIdx` changes values between 0 and 1 to select each write buffer.

	// audio buffers
	DRV_I2S_DATA16 __attribute__ ((aligned (32))) 
	    App_Audio_OutBuffer[2][NUM_SAMPLES];
	DRV_I2S_DATA16 __attribute__ ((aligned (32)))
	    App_Audio_InBuffer[NUM_SAMPLES];

In the Application Data section, around line 56, add the following lines to create data objects, of the `APP_DATA` and `WAVHEADER` structures, that will be used in the app.
  
	APP_DATA appData;
	WAVHEADER wav;

In the Application Callback Functions, around line 65, add the lines to add the USB Host Layer, File System Event Handlers.  Also a callback function which is executed when the DMA has just finished transferring one buffer to the codec. It simply changes the state of the app so that a new buffer will be sent to the DMA:

	USB_HOST_EVENT_RESPONSE APP_USBHostEventHandler (USB_HOST_EVENT event, void * eventData, uintptr_t context)
	{
	    switch (event)
	    {
	        case USB_HOST_EVENT_DEVICE_UNSUPPORTED:
	        default:
	            break;
	    }
	    return(USB_HOST_EVENT_RESPONSE_NONE);
	}
	
	void APP_SYSFSEventHandler(SYS_FS_EVENT event, void * eventData, uintptr_t context)
	{
	    switch(event)
	    {
	        case SYS_FS_EVENT_MOUNT:
	            appData.msdConnected = true;
	            break;
	            
	        case SYS_FS_EVENT_UNMOUNT:
	            appData.msdConnected = false;
	            appData.state = APP_STATE_WAIT_FOR_DEVICE_ATTACH;
	            break;
	            
	        default:
	            break;
	    }
	}
	
	void _codecTxBufferComplete()
	{
	    //Next State -- after the buffer complete interrupt.
	    if(!SYS_FS_FileEOF(appData.fileHandle))
	    {
	        appData.state = APP_STATE_CODEC_ADD_BUFFER;
	    }
	    else
	    {
	        appData.state = APP_STATE_CLOSE_FILE;
	    }
	}

In the Application Initialization and State Machine Functions, around line 125, add the following function, which initializes the `codecData` struct:

	void _audioCodecInitialize (AUDIO_CODEC_DATA* codecData)
	{
	    codecData->handle = DRV_HANDLE_INVALID;
	    codecData->context = 0;
	    codecData->bufferHandler = 
	           (DRV_CODEC_BUFFER_EVENT_HANDLER) _codecTxBufferComplete;
	    codecData->bufferSize0 = 0;
	    codecData->bufferSize1 = 0;
	    codecData->bufWrIdx = 0;
	    codecData-> txBufObj0 = 
	            (uint8_t *)App_Audio_OutBuffer[codecData->bufWrIdx];
	}

At around line 145, change the `APP_Initialize` function as follows, to add initialization of additional variables used in this app and also to call the function to initialize the codec variables:

	void APP_Initialize ( void )
	{
	    /* Place the App state machine in its initial state. */
	    appData.state = APP_STATE_CODEC_OPEN;
	    _audioCodecInitialize (&appData.codecData);
	    appData.msdConnected = false;
	    appData.delay = BUFFER_CLEAR_DELAY;
	}

At around line 163, replace the `APP_Tasks` function with the following lines. This is the heart of the application and consists of a state machine. The codec driver and MSD client drivers are is also implemented as separate state machine running in parallel.
The states perform the following functions:

`APP_STATE_CODEC_OPEN`: Wait until the codec has finished initializing, and then call the codec's Open function. Once a valid handle is returned, then advance to the next state.

`APP_STATE_CODEC_SET_BUFFER_HANDLER`: Call a routine to tell the codec driver the name of our call back function, `_codecTxBufferComplete`, which gets called when a DMA transfer has completed. Then advance to the next state.

`APP_STATE_BUS_ENABLE`: Call a routine to register an event handler with the File System to handle un/mount events.  Call a routine to register an event handler with the USB Host Layer and enable the USB bus.  Then advance to the next state.

`APP_STATE_WAIT_FOR_BUS_ENABLE_COMPLETE`: Continuously check if the USB bus to be enabled.  Once the USB bus is enabled, advance to the next state.

`APP_STATE_WAIT_FOR_DEVICE_ATTACH`:  Waiting for the Mount event from the File System.  After the USB bus is enabled, the File System will send a Mount event to the application when a USB Pen drive is plugged into the board and is ready to be accessed by the File System.  Once the File System calls the registered callback routine which sets the bool `msdConnected` as true.  This then allows advance to the next state.

`APP_STATE_OPEN_FILE`: Use the File System `SYS_FS_FileOpen` routine to open the file for reading.  A static string of the file’s name and location, “`/mnt/myDrive1/HelloWorld.wav`”, will be used for simplicity.  It will continuously loop until the file is opened with a valid handle.  Then advance to the next file.

`APP_STATE_READ_HEADER`:  Read the header of the WAV file, into the WAV file header structure, using the File System `SYS_FS_FileRead` routine.  Sets the codec sample rate according to the rate found in the header of the WAV file using the codec driver’s `DRV_CODEC_SamplingRateSet` routine.  Then advance to the next state.

`APP_STATE_READ_DATA`: Read data from the file into the input buffer.  If there wasn’t an error, copy the data to the output buffer (decode data to the output buffer if the data was encoded).  Point the codec Tx buffer object to the beginning of the output buffer.  Sync the left and right channels to the appropriate I2S channels using the coded driver’s `DRV_CODEC_LRCLK_Sync` routine.  Call the codec's `DRV_CODEC_BufferAddWrite` routine to add the just-filled output buffer to the DMA queue, to be transferred to the codec. Assuming the handle passed back is valid, a new output buffer is pointed to.  The `SYS_FS_FileRead` is immediately called again to fill the input data buffer.  The input data is copied/decoded into the new output buffer and it is pointed to by the new Tx buffer object.  Then advance to wait for the next buffer to complete its DMA transfer (`APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE`).

`APP_STATE_CODEC_ADD_BUFFER`: Call’s the codec’s `DRV_CODEC_LRCLK_Sync` routine, to sync left and right channel data, when first starting to output a file’s data to the codec.  Call the codec's `DRV_CODEC_BufferAddWrite` routine to add the just-filled output buffer to the DMA queue, to be transferred to the codec. Assuming the handle passed back is valid, a new output buffer is pointed to.  The `SYS_FS_FileRead` is immediately called again to fill the input data buffer.  Then the input data is transferred to the next output buffer while the first DMA transfer is taking place so that when the DMA has finished, it will be ready to be sent right away. The end of file (EOF) is checked for with the `SYS_FS_FileEOF` routine.  When EOF is detected, the state that closes the file is chosen.  If EOF is not detected, operations continue as normal.  Then advance to the next state.

`APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE`: The application loops here while the DMA transfer is being completed. When done, the call back routine `_codecTxBufferComplete` will be called, which changes the state back to `APP_STATE_CODEC_ADD_BUFFER` unless the end of file (EOF) has been reached.  In the case EOF has been reached, advance to the next state to close the file.

`APP_STATE_CLOSE_FILE`: The delay is counted down to give time for all buffers to settle.  Then the File System routine `SYS_FS_FileClose` is used to close the file.  The state is set to go back to checking if there is an MSD attached and the delay is reset.  The app will continue opening, playing, and closing the same file.

	void APP_Tasks ( void )
	{
	    /* Check the application's current state. */
	    switch ( appData.state )
	    {
	        /* Application's initial state. */
	        case APP_STATE_CODEC_OPEN:
	        {
	            // see if codec is done initializing
	            SYS_STATUS status = DRV_CODEC_Status(sysObjdrvCodec0);
	            if (SYS_STATUS_READY == status)
	            {
	                // This means the driver can now be opened.
	                // a client opens the driver object to get an Handle
	                appData.codecData.handle = DRV_CODEC_Open(DRV_CODEC_INDEX_0, 
	                    DRV_IO_INTENT_WRITE | DRV_IO_INTENT_EXCLUSIVE);       
	                if(appData.codecData.handle != DRV_HANDLE_INVALID)
	                {
	                    appData.state = APP_STATE_CODEC_SET_BUFFER_HANDLER;
	                }            
	            }
	            break;
	        }
	        case APP_STATE_CODEC_SET_BUFFER_HANDLER:
	        {
	        // set a handler for the audio buffer completion event
	            DRV_CODEC_BufferEventHandlerSet(appData.codecData.handle, 
	                                            appData.codecData.bufHandler, 
	                                            appData.codecData.context);
	            appData.state = APP_STATE_BUS_ENABLE;
	            break;
	        }
	        case APP_STATE_BUS_ENABLE:
	        {
	           // set the event handler and enable the bus
	            SYS_FS_EventHandlerSet(APP_SYSFSEventHandler, (uintptr_t)NULL);
	            USB_HOST_EventHandlerSet(APP_USBHostEventHandler, 0);
	            USB_HOST_BusEnable(0);
	            appData.state = APP_STATE_WAIT_FOR_BUS_ENABLE_COMPLETE;
	            break;
	        }
	        case APP_STATE_WAIT_FOR_BUS_ENABLE_COMPLETE:
	        {
	            if(USB_HOST_BusIsEnabled(0))
	            {
	                appData.state = APP_STATE_WAIT_FOR_DEVICE_ATTACH;
	            }
	            break;
	        }
	        case APP_STATE_WAIT_FOR_DEVICE_ATTACH:
	        {
	            /* Wait for device attach. The state machine will move
	             * to the next state when the attach event
	             * is received.  */
	            if(appData.msdConnected)
	            {
	                appData.state = APP_STATE_OPEN_FILE;
	            }
	            break;
	        }
	        case APP_STATE_OPEN_FILE:
	        {
	            appData.fileHandle = SYS_FS_FileOpen("/mnt/myDrive1/HelloWorld.wav", (SYS_FS_FILE_OPEN_READ));
	            if(appData.fileHandle != SYS_FS_HANDLE_INVALID)
	            {
	                // could not open the file -- 
	                appData.state = APP_STATE_READ_HEADER;
	            }
	            break;
	        }
	        case APP_STATE_READ_HEADER:
	        {
	            appData.codecData.bufSize0 = SYS_FS_FileRead( appData.fileHandle, &wav, sizeof(wav));
	            if( appData.codecData.bufSize0 != -1)
	            {
	                // Set sample rate to what was found in the header
	                DRV_CODEC_SamplingRateSet(appData.codecData.handle, wav.samplesPerSec);
	                appData.state = APP_STATE_READ_DATA;
	            }
	            break;
	        }
	        case APP_STATE_READ_DATA:
	        {
	            // Read first buffer of data in the file
	            appData.codecData.bufSize0 = SYS_FS_FileRead( appData.fileHandle,
	                        (uint8_t *) App_Audio_InBuffer, BUFFER_SIZE);
	            
	            // Check to make sure there is no error and some data was read
	            if( (appData.codecData.bufSize0 != -1) && (appData.codecData.bufSize0 != 0)
	                    && !SYS_FS_FileEOF(appData.fileHandle))
	            {
	                // Transfer data read into an output buffer
	                memcpy(App_Audio_OutBuffer[0], App_Audio_InBuffer, 
	                        appData.codecData.bufSize0);
	                appData.codecData.txBufObj0 = (uint8_t *)App_Audio_OutBuffer[0];
	                
	                DRV_CODEC_LRCLK_Sync(appData.codecData.handle);
	                DRV_CODEC_BufferAddWrite(appData.codecData.handle,
	                                            &appData.codecData.wrBufHandle0,
	                                            appData.codecData.txBufObj0,
	                                            appData.codecData.bufSize0);
	                if( appData.codecData.wrBufHandle0 != DRV_CODEC_BUFFER_HANDLE_INVALID )
	                {
	                    appData.codecData.bufWrIdx = 1 - appData.codecData.bufWrIdx;
	
	                    appData.codecData.bufSize1 = SYS_FS_FileRead( appData.fileHandle,
	                                (uint8_t *) App_Audio_InBuffer, BUFFER_SIZE);
	                    if( (appData.codecData.bufSize1 != -1) && !SYS_FS_FileEOF( appData.fileHandle ) )
	                    {
	                        memcpy(App_Audio_OutBuffer[1], App_Audio_InBuffer, 
	                                appData.codecData.bufSize1);
	                        appData.codecData.txBufObj1 = (uint8_t *) App_Audio_OutBuffer[appData.codecData.bufWrIdx];
	                        appData.state = APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE;
	                    }
	                }
	            }
	            break;
	        }
	        case APP_STATE_CODEC_ADD_BUFFER:
	        {
	            if(!SYS_FS_FileEOF(appData.fileHandle))
	            {
	                if( !appData.codecData.bufWrIdx )
	                {
	                    DRV_CODEC_BufferAddWrite(appData.codecData.handle,
	                                                &appData.codecData.wrBufHandle0,
	                                                appData.codecData.txBufObj0,
	                                                appData.codecData.bufSize0);
	                    if( appData.codecData.wrBufHandle0 != DRV_CODEC_BUFFER_HANDLE_INVALID )
	                    {
	                        appData.codecData.bufWrIdx = 1 - appData.codecData.bufWrIdx;
	
	                        appData.codecData.bufSize1 = SYS_FS_FileRead( appData.fileHandle,
	                                    (uint8_t *) App_Audio_InBuffer, BUFFER_SIZE);
	                        if( (appData.codecData.bufSize0 != -1) && (appData.codecData.bufSize0 != 0)
	                                && !SYS_FS_FileEOF(appData.fileHandle))
	                        {
	                            memcpy(App_Audio_OutBuffer[1], App_Audio_InBuffer, 
	                                    appData.codecData.bufSize1);
	                            appData.codecData.txBufObj1 = (uint8_t *) App_Audio_OutBuffer[appData.codecData.bufWrIdx];
	                            appData.state = APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE;
	                        }
	                        else
	                        {
	                            appData.state = APP_STATE_CLOSE_FILE;
	                            appData.codecData.bufSize1 = 0;
	                        }
	                    }
	                }
	                else
	                {
	                    DRV_CODEC_BufferAddWrite(appData.codecData.handle,
	                                                &appData.codecData.wrBufHandle1,
	                                                appData.codecData.txBufObj1,
	                                                appData.codecData.bufSize1);
	                    if( appData.codecData.wrBufHandle1 != DRV_CODEC_BUFFER_HANDLE_INVALID )
	                    {
	                        appData.codecData.bufWrIdx = 1 - appData.codecData.bufWrIdx;
	
	                        appData.codecData.bufSize0 = SYS_FS_FileRead( appData.fileHandle,
	                                    (uint8_t *) App_Audio_InBuffer, BUFFER_SIZE);
	                        if( (appData.codecData.bufSize0 != -1) && (appData.codecData.bufSize0 != 0)
	                                && !SYS_FS_FileEOF(appData.fileHandle))
	                        {
	                            memcpy(App_Audio_OutBuffer[0], App_Audio_InBuffer, 
	                                    appData.codecData.bufSize0);
	                            appData.codecData.txBufObj0 = (uint8_t *) App_Audio_OutBuffer[0];
	                            appData.state = APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE;
	                        }
	                        else
	                        {
	                            appData.state = APP_STATE_CLOSE_FILE;
	                            appData.codecData.bufSize0 = 0;
	                        }
	                    }
	                }
	            }
	            break;
	        }
	        case APP_STATE_CODEC_WAIT_FOR_BUFFER_COMPLETE:
	        {
	            break;
	        }
	        case APP_STATE_CLOSE_FILE:
	        {
	            if(!appData.delay--)
	            {
	                SYS_FS_FileClose( appData.fileHandle );
	                appData.state = APP_STATE_WAIT_FOR_DEVICE_ATTACH;
	                appData.delay = BUFFER_CLEAR_DELAY;
	            }
	            break;
	        }
	        /* The default state should never be executed. */
	        default:
	        {
	            /* TODO: Handle error in application's state machine. */
	            break;
	        }
	    }
	}

**Running the Demonstration**

After making modifications as instructed above, click on the ![](images/makeandprogram.png)  icon to build the code, program the SAM E70 microcontroller and then run it.

Plug a flash drive containing the file "HelloWorld.wav" into the TARGET_USB (J200) socket of the E70 Xplained Ultra board.

If you have a pair of headphones connected to the WM8904 module's HP OUT jack, you should hear “Hello World” repeating.

**Discussion**

The application starts off by calling `SYS_Initialize` in the file initialization.c, to initialize the various peripherals that were selected in MHC (clocks, timer, I2C, I2S, audio codec, USB, etc.). Near the end of that routine, the application initialization routine `APP_Initialize` is called, where several variables are initialized in the structures `appData` and `appData.codecData`.

After initialization, control passes into the routine `SYS_Tasks` in tasks.c, which is just a tight while loop calling either the task routine for the code (e.g. `DRV_WM8904_Tasks`) or the one for the application (`APP_Tasks`). Both are implemented as state machines.
This app used double buffering in order to load up output data to deliver to the codec.  This is ping-pong buffer case is a better model to start with in most cases. If one cannot guarantee how fast audio might be arriving, such as when it comes in via USB from a PC, then sometimes it is necessary to have even more buffers arranged in a circular fashion, with a pointer to the buffer being filled, and another to the buffer being output.

## Appendix: Creating a WAV file

**Introduction**

In the above project, we create an app to decode a WAV file.  Even though the WAV file is raw PCM data, the same technique will apply for most all audio decoding.

In order to use a WAV file for this project, you can either create your own unique file, convert a file from another format, or download one from the internet.


One way to create it would be to use the audio_enc application the [audio repo](https://github.com/Microchip-MPLAB-Harmony/audio/tree/master/apps).

As an alternative, in this appendix we will go through the steps on creating a WAV file on a PC and then using it as is.
  
**Tools**

In order to create the WAV file, you will need the following tools.

1.	[Audacity](https://sourceforge.net/projects/audacity/) (A free audio editor/recorder)
2.	Microphone (Built-in PC mic should be fine)
3.	Headphone/Speakers (Built-in PC speakers should be fine)

**Setup**

Follow these steps in order to setup your working environment.

1.	Download Audacity.  You can download it free from [here]([Audacity](https://sourceforge.net/projects/audacity/)).
2.	Run the Audacity installer to install on your PC.
3.	Installing using defaults.
4.	Open the Audacity app.  It should look similar to the below.
 
    ![](images/create_wav1.png)

5.	Select the appropriate microphone you will be speaking into, if your system has multiple.
 
    ![](images/create_wav2.png)

6.	Select the appropriate headphones/speakers you will be listening from, if your system has multiple.
 
    ![](images/create_wav3.png)

7.	Select the number of audio channels in the WAV file.  We will be using stereo (2 channels).
 
    ![](images/create_wav4.png)

8.	Select the sample rate of the WAV file.  16,000 will be more than sufficient for speech.
 
    ![](images/create_wav5.png)

**Create Recording**

Follow these steps in order to create a WAV file to use.

1.	Click on the “Record” button to begin recording audio from the selected mic.
 
    ![](images/create_wav6.png)

2.	Begin speaking after clicking the record button.  While recording is in progress, you will see the waveform of both channels of your data appear within Audacity.  
 
    ![](images/create_wav7.png)

3.	Click on the “Stop” button to end your recording session.
 
    ![](images/create_wav8.png)

**Listen to Recording**

Use the following steps to listen to the recording that was just made.
  
1.	Click on the “Play” button to hear the recording play back via the selected headphone/speaker output.

    ![](images/create_wav9.png)
 
**Export WAV**

Now that the recording is done, use these steps to export the WAV file.

1.	Select File-> Export-> Export as WAV as show below.
  
    ![](images/create_wav10.png)

2.	Click “Save” to save the file with an identifying name to a known location as a 16-bit PCM WAV file.
 
    ![](images/create_wav11.png)

3.	Click “OK” to finish saving the file to your PC.
 
    ![](images/create_wav12.png)

**Discussion**

By following the steps above, you would have created a WAV file that is playable by many apps on your PC as well.  There are many options that the WAV file could have been configured with, e.g. bit depths, sample rates, number of channels, etc.  If you are having trouble creating your file, refer to help in [Audacity](https://sourceforge.net/projects/audacity/).

Copy the file from the PC to a flash drive, and then insert the flash drive into the TARGET_USB (J200) socket of the E70 Xplained Ultra board. 


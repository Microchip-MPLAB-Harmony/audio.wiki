# Audio Overview

This Wiki provides a brief overview of audio and Harmony support for audio.

----------

### Description

This repository contains a variety of audio-related firmware projects that demonstrate the capabilities of the [MPLAB Harmony 3](https://www.microchip.com/mplab/mplab-harmony) audio offerings. Each example application project describes its hardware setup, block diagram, requirements, hardware compatibility and operation.  Many of these applications can be used as the basis for fully featured products. They may contain integration with other technologies including USB, graphics or RTOS. This repository also contains drivers for hardware codecs that can be connected to development boards, such as the [WM8904 Codec Daughter Card](https://www.microchip.com/DevelopmentTools/ProductDetails/ac328904).  Finally, it contains BSP Audio Templates that can be used to make configuring a new audio project a matter of just a few mouse clicks.

Prior to using this demonstration, it is recommended to review the MPLAB Harmony Release Notes (`help_audio_rel_notes.pdf`) for any known issues. It is located in the [audio/doc](https://github.com/Microchip-MPLAB-Harmony/audio/tree/master/doc) folder.

The sample demonstration projects are in the [audio/apps](https://github.com/Microchip-MPLAB-Harmony/audio/tree/master/apps) folder. The external audio codec drivers are found in the [audio/driver](https://github.com/Microchip-MPLAB-Harmony/audio/tree/master/driver/) folder. Templates for Python functions to enable building quick applications are found in the [audio/templates](https://github.com/Microchip-MPLAB-Harmony/audio/tree/master/templates/) folder.

![](images/exclamation.jpg) **Important!** This repository only contains the files for the audio applications, drivers and templates.
Although you can build the applications standalone from within this repository, you will not be able to run the MHC or regenerate the code without the other Harmony repositories.  Please refer to the MPLAB Harmony Release Notes in the [audio/doc](https://github.com/Microchip-MPLAB-Harmony/audio/tree/master/doc) for the other Harmony repositories required to work with this one.

### Legal
Please review the Software License Agreement (`mplab_harmony_license.txt`) prior to using MPLAB Harmony. It is the responsibility of the end-user to know and understand the software license agreement terms regarding the Microchip and third-party software that is provided in this installation. A copy of the agreement is available in the [audio/doc](https://github.com/Microchip-MPLAB-Harmony/audio/tree/master/doc) folder of your MPLAB Harmony installation.

## Digital Audio Basics

This section covers key concepts in digital audio.

### Description

**If you are new to digital audio, this section provides definitions of basic concepts found in most discussions of digital audio.**

Digital audio is sound that has been converted into digital form, by taking samples at a repeated rate (called the **sample rate** or **sampling rate**), at a particular resolution expressed as the number of bits per sample (called the **bit-depth**).

![](images/sample_rate.jpg)

For example, audio stored on a compact disk (CD) is sampled at 44,100 samples/second, or 44.1 kHz, and saved as 16-bit signed samples. Other common sample rates are 8 kHz or 16 kHz for telephony-quality voice, 48 kHz for DVD audio, and 96 kHz for high-definition audio. The sample rate must be at least twice as fast as the highest frequency that is to  be converted; therefore CD's have an upper frequency limit of 22.05 kHz. High-definition audio may also use 20, 24, or even 32-bits per sample.

Low-quality voice may be sampled at only 8 bits per sample. Higher bit depths reduce the SNR (signal to noise ratio). Changing from a lower sample rate to a higher one is called upsampling; changing from a higher sample rate to a lower one is called downsampling. 

Sound is converted into digital using a analog to digital converter (ADC), connected to a microphone or other analog audio input, and converted from digital back to analog using a digital to analog converter (DAC) connected to an amplifier and then a speaker or pair of headphones.

After being sampled, digital sound may be stored in several formats. Some formats compress the audio to save space.

### Audio Overview Digital Audio Basics

Compression can be either lossless, meaning the audio when uncompressed, will be exactly the same as the input; other formats may be lossy, meaning some of the original audio may be lost, but it will usually be sounds that are hard to hear. Lossy compression typically achieves much higher compression rates than lossless (lossy compressing down to 5% to 20% of the original size, compared to 50%-60% for lossless). Compression and decompression is done by software codecs.

![](images/common_audio_formats.jpg)

### I2S Audio

There are various digital audio interfaces, designed to connect components together, either on the same board or via cables between boards. The one that is most relevant for us is I2S (Inter-IC sound) protocol which specifies a specific interface commonly used to connect hardware codecs, DACs, Bluetooth modules, and MCUs on the same board. It is not intended to be used over cables.

An I2S interface consists of the the following signals:

- Word clock line, which runs at the sampling rate and also indicates left/right channel, often abbreviated as LRCLK
- Bit clock line, often abbreviated as BCLK. The bit clock pulses once for each discrete bit of data on the data lines.
  The bit clock rate = sample rate * # of channels * # of bits / channel e.g. for CD audio, 44.1 kHz * 2 channels (stereo) * 16 bits/channel = 1.4112 MHz
- One or two serial data lines for input and output (ADCDAT and DACDAT)

Although not part of the standard, there is often a master clock (MCLK) typically running at 256 times the sample rate used for synchronization.

A typical codec may support both I2S format, and one or two variations (left-justified and/or right justified):

![](images/data_formats.jpg)

In I2S format, as shown in the top half of the figure above, LRCLK is low for the left channel and high for the right channel. The most-significant bit (MSb) of the left channel data starts one bit clock (BCLK) late, such that the least significant bit (LSb) is actually in the right channel side.  In Left-Justified format, as shown in bottom half of the figure above, LRCLK is high for the left channel, and low for the right channel, and the most-significant bit (MSb) is lined up with the LRCLK and does not spill over into the opposite channel.

Below is a oscilloscope photo showing the LRCLK in yellow, and data in blue. Only the left channel has audio. The overlap in the I2S format is clearly visible, as well as the 16 individual data bits.

![](images/i2s_scope.jpg)

A codec or Bluetooth module can act as a Master, in which it generates the I2S clocks BCLK and LRCLK and sends them to the MCU (with the MCU providing a Master Clock):

![](images/i2s_slave_master.jpg)

If the MCU generates the I2S clocks BCLK and LRCLK, the codec or Bluetooth module is the Slave:

![](images/i2s_master_slave.jpg)

## Digital Audio in Harmony

This section describes how digital audio is implemented in Harmony.

### Description

Audio projects in Harmony consist of an application, plus associated drivers and peripheral libraries (PLIBs). Projects using Harmony audio typically connect to either a hardware codec or DAC external to the MCU, using a I2S interface for audio. Some projects may also make use of USB.

![](images/harmony_audio_block_diagram.jpg)

The block diagram above depicts a generic audio application that sends audio to a hardware codec or DAC connected to a pair of headphones.  The application interfaces directly with a Codec Driver and a Timer. The Codec Driver in turn interfaces with an I2S Driver, and in this case, an I2C Driver which sends commands to and receives status from the DAC or codec via the I2C/TWIHS PLIB. In other instances an SPI interface might be used. The I2S Driver interfaces with an I2S-capable PLIB, which may be implemented using an SPI, SPI, or I2SC hardware module depending on the MCU. The I2S Driver also uses DMA to transfer audio from the application's audio buffer to the I2S-capable peripheral.

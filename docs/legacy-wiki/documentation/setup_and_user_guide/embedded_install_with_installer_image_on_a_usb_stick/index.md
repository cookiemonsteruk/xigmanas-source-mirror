<div class="dokuwiki export">

# Installing XigmaNAS embedded using a USB installer stick

<div class="level1">

Here's a fast way to get a XigmaNAS server running. The embedded installation is recommended because it provides the most resilient experience for most users.

To get started, you'll need two 4GB or bigger USB sticks:

- <div class="li">

  One that you'll write the installer image to.

  </div>

- <div class="li">

  One that you will install XigmaNAS to and use in the server as the boot device.

  </div>

</div>

## Instructions

<div class="level2">

Step 1. Create the installer USB stick.

1.  <div class="li">

    First, download the latest “LiveUSB” .img.gz installer file.

    </div>

2.  <div class="li">

    Uncompress that file to get the `.img` image file.

    </div>

    1.  <div class="li">

        Under Linux, use `gunzip -k filename.img.gz`

        </div>

3.  <div class="li">

    Write the `.img` file to a USB stick

    </div>

    1.  <div class="li">

        Under Linux, use `dd if=filename.img of=/dev/sdX bs=4M`

        </div>

    2.  <div class="li">

        Under Windows, use a program like <a href="http://sourceforge.net/projects/win32diskimager/files/latest/download" class="urlextern" rel="ugc nofollow" title="http://sourceforge.net/projects/win32diskimager/files/latest/download">Win32DiskManager</a>

        </div>

Step 2. Prepare the USB stick that XigmaNAS embedded will be installed to.

1.  <div class="li">

    Format the other USB stick with a GPT partition table and an empty FAT32 partition.

    </div>

Step 3. Boot the server.

1.  <div class="li">

    Initially, boot the server using the installer USB stick only.

    </div>

2.  <div class="li">

    Plug in the second, empty USB stick once the server boots to the XigmaNAS login screen.

    </div>

3.  <div class="li">

    Proceed with the [installation instructions](../installation_and_configuration_overview/index.md).

    </div>

</div>

</div>

<div class="dokuwiki export">

# Network Configuration

<div class="level2">

*A lot of this should be determined by your network administrator (which may be you).* You are responsible for knowing and understanding the correct/proper settings to use in your network. Failure to use the correct settings may cause your XigmaNAS server to work slowly, improperly or not at all. *You are responsible for knowing how to manage your network and knowing the correct settings in your environment*. Incorrect settings in **your** network **or** XigmaNAS may adversely affect the performance of other network devices/services or prevent them from working at all, so make sure you understand your network before adding any new devices or services to it.

</div>

## Network\|Interface Management:

<div class="level3">

Your network adapters should have already been configured from the console after initial installation. Most often, the network is set for “auto”, and it detects the correct network card/driver. If not, you should be able to configure them on this screen.

</div>

## Network\|LAN Management:

<div class="level3">

On this screen you can configure:

- <div class="li">

  Use of DHCP or Static IP configuration

  </div>

- <div class="li">

  Gateway, one of the most important settings. This should have been configured already during initial set-up.

  </div>

- <div class="li">

  Whether or not to use IPv6

  </div>

- <div class="li">

  MTU

  </div>

- <div class="li">

  Media Type (10baseT, 100baseTX, 1000baseTX, 1000baseSX, or autoselect)

  </div>

</div>

## System\|General Setup:

<div class="level3">

Here you'll want to fill in:

- <div class="li">

  Hostname

  </div>

- <div class="li">

  Domain

  </div>

- <div class="li">

  IPv4 and/or IPv6 <span class="abbr" title="Domain Name System">DNS</span> Servers (If using static IP, otherwise, these should be locked)

  </div>

You'll also be able to modify (if you want):

- <div class="li">

  The WebGUI default username

  </div>

- <div class="li">

  HTTP or HTTPS

  </div>

- <div class="li">

  WebGUI port

  </div>

- <div class="li">

  HTTPS certificate (if using HTTPS, otherwise not displayed) XigmaNAS will self-create one for you if you don't supply one.

  </div>

- <div class="li">

  Private Key (for SSH machine identity verification)

  </div>

- <div class="li">

  Language (defaults to English)

  </div>

- <div class="li">

  Time Zone and system time (or use of a time server)

  </div>

</div>

## System\|General\|Password:

<div class="level3">

Here, you can replace the default password.

</div>

</div>

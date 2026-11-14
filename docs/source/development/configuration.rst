Configuration
=============

The speaker has no central configuration file. The image carries the
system configuration (``ci/device/``); what a device learns or a parent sets
lives on the ``/data`` partition, outside the A/B root slots, so it survives
updates (DEC-025). Settings are changed through the Web UI and its API
(:doc:`api_reference`); credentials are only ever entered there.

In the Image
------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - File (``ci/device/``)
     - What it configures
   * - ``camilladsp.yml``
     - The DSP pipeline (DEC-051-054); installed as
       ``/etc/camilladsp/config.yml``. See `The DSP`_.
   * - ``asound.conf``, ``snd-aloop.conf``
     - ALSA: every source and the announcer play to ``speaker`` (a plug and a
       dmix) into a loopback that CamillaDSP reads (DEC-033, DEC-036).
   * - ``kds-hat-init.sh``
     - The DA7213 codec's mixer at boot: the line-out path, the amplifier's
       gain ramping (DEC-050).
   * - ``shairport-sync.conf``, ``bluealsa-sink-only.conf``
     - The AirPlay and Bluetooth receivers.
   * - ``kds-device-config.sh``
     - Per-device settings at boot from the boot partition
       (``/boot/firmware/kds``): Wi-Fi, SSH keys; host keys and Bluetooth
       pairings kept on ``/data``.

On the Device (``/data``)
-------------------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Path
     - Contents
   * - ``/data/audio/volume.json``
     - The volume and the parent's limit (VOL_REQ_001, DEC-049).
   * - ``/data/audio/bass.json``
     - The bass fill curve, ``max_db`` and ``top_db`` (DEC-053); the default,
       +6 dB at every volume, when missing.
   * - ``/data/api/tokens.json``
     - Access tokens for the API (children's and parents').
   * - ``/data/api/alarms.json``
     - Alarms and schedules.
   * - ``/data/radio/stations.json``
     - Radio stations.
   * - ``/data/podcasts``
     - Podcast subscriptions and downloads.
   * - ``/data/messages``, ``/data/tts-cache``
     - Recorded messages and synthesized speech.
   * - ``/data/librespot``
     - Spotify Connect's state, set up from the Web UI.
   * - ``/data/tls``
     - The HTTPS certificate.
   * - ``/data/ssh``, ``/data/bluetooth``
     - SSH host keys and Bluetooth pairings.
   * - ``/data/ota/staging``
     - A downloaded update bundle.

Environment Variables
---------------------

Only for development and tests; the services need none on the device.

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Variable
     - Description
   * - ``KDS_WEB_DIR``
     - Where the API Server serves the Web UI from (default: the installed
       build).
   * - ``OTA_CHECK_INTERVAL_SECS``
     - How often the OTA Updater checks for updates (default: weekly, after a
       check at boot).
   * - ``OTA_REBOOT_GRACE_SECS``
     - How long the OTA Updater waits before rebooting into an update.

The DSP
-------

``ci/device/camilladsp.yml`` is one mono pipeline for the single driver: a
box EQ fitted by REW (DEC-054), then the bass split at 150 Hz with the fill,
the virtual bass (DEC-052) and the bass compressor, then loudness, the
look-ahead limiter and the clipper (DEC-051). The device volume is the
codec's analog gain, not CamillaDSP's (DEC-050). The config's comments
explain each stage. Changing it:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Command
     - Does
   * - ``make -C ci dsp-import-rew FILE=...``
     - Imports a box EQ exported by REW, within limits, and tests the config
       offline (DEC-054; protocol in :doc:`hardware-measurements`).
   * - ``make -C ci test-dsp``
     - Checks the config through the image's CamillaDSP with test signals.
   * - ``make -C ci dsp-variant PI_HOST=... VARIANT=...``
     - Plays a variant on the speaker for A/B listening: ``installed``,
       ``repo``, ``no-eq``, ``no-vb``, ``no-duck``, ``no-loudness``,
       ``no-fill``, ``flat``. Not saved.
   * - ``make -C ci dsp-tune PI_HOST=...``
     - Tunes live with CamillaGUI on this computer (it plays ``no-vb``, as
       CamillaGUI doesn't know the virtual bass filter).
   * - ``POST /api/audio/bass``
     - Sets the bass fill curve on the device (an admin token over HTTPS).

A change to ``camilladsp.yml`` reaches devices with the next update.

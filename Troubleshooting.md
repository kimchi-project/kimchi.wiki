* [Virtualization tab was not loaded](#virtualization-tab-was-not-loaded)
* [Nested virtualization](#nested-virtualization)

# Virtualization tab was not loaded

When wokd service is running and you can access Wok in your browser https://localhost:8001 but you don't see any virtualization tab, it means Wok was not able to load Kimchi and there will be a message like:

    Failed to import plugin wok.plugins.kimchi.Kimchi, error: XXX

You can easily get this message by running wokd manually:

    # Stopping wokd service
    sudo service wokd stop

    # Start wokd manually and looking at the output
    sudo python3 /bin/wokd --environment=dev

To stop wokd you started manually, do Ctrl+C

In most of the cases, it is a dependency issue. Otherwise, open an issue at [https://github.com/kimchi-project/kimchi/issues](https://github.com/kimchi-project/wok/issues)

# Nested virtualization

When running Kimchi in a nested virtualized environment, make sure you proper set up the `default` network on libvirt.

By default, it will try to bind to `192.168.122.X` which will be already in use.

Change to `192.168.123.X` or any other available IP range in your system:

    sudo virsh net-edit default

Replace `191.169.122.X` in the XML

    <network>
      <name>default</name>
      <forward mode='nat'/>
      <bridge name='virbr0' stp='on' delay='0'/>
      <ip address='192.168.123.1' netmask='255.255.255.0'>
        <dhcp>
          <range start='192.168.123.2' end='192.168.123.254'/>
        </dhcp>
      </ip>
    </network>

== About Notification Plugins ==

(under construction)

Fink has the ability to notify you of what it's doing in a number of ways.  For details on the plugins that are available in your Fink installation, run &lt;code&gt;fink plugins&lt;/code&gt;. Since [[Fink:Roadmap:0.26_new_features|version 0.26]] fink supports more than one plugin at a time.

== Configuring Notification Plugins ==

To enable a specific notification plugin, you must edit &lt;code&gt;/sw/etc/fink.conf&lt;/code&gt;, and add the line:

  NotifyPlugin: '''PluginName'''

=== Null ===

This plugin is used when no other plugin is available.  It does nothing!

=== Growl ===

This plugin will give you notifications through [http://www.growl.info Growl] (which can itself be configured to give you info in many different ways).  This is the default plugin if Growl is available, otherwise the '''Null''' plugin is used.  For Fink to find it, you must install Growl manually (and, when asked, make sure you install it globally, not just for your user), and you '''must''' have Mac::Growl installed for the perl version that is your system perl (ie, the perl in &lt;code&gt;/usr/bin/perl&lt;/code&gt;). Mac::Growl is available in fink (the &lt;code&gt;mac-growl-pmXXX&lt;/code&gt; package), or, if you must, you can get Mac::Growl from cpan.

You can get the perl version by running &lt;code&gt;/usr/bin/perl --version&lt;/code&gt;.

  $ /usr/bin/perl --version
  
  This is perl, v5.8.6 built for darwin-thread-multi-2level
  (with 2 registered patches, see perl -V for more detail)
  
  $ fink list mac-growl
  Information about 5200 packages read in 8 seconds.
       mac-growl-pm581                        0.7-10                        Perl
 module for GROWL notification system
  $ fink install mac-growl-pm586

[[Image:Fink_Growl.png|center]]

=== QuickSilver ===

[http://quicksilver.blacktree.com/ Quicksilver] is a system tool that does many things, including Growl-like notifications and Spotlight-like search and application launching.  To use '''Quicksilver''' notifications, just [http://quicksilver.blacktree.com/ install QuickSilver] and set &quot;&lt;code&gt;NotifyPlugin: QuickSilver&lt;/code&gt;&quot; in your &lt;code&gt;fink.conf&lt;/code&gt;.

=== Say ===

Uses &lt;code&gt;osascript&lt;/code&gt; to notify you with Apple's text-to-speech engine.  To use '''Say''' notifications, just set &quot;&lt;code&gt;NotifyPlugin: Say&lt;/code&gt;&quot; in your &lt;code&gt;fink.conf&lt;/code&gt;.

=== Syslog ===

Uses &lt;code&gt;/usr/bin/logger&lt;/code&gt; to log Fink actions to &lt;code&gt;/var/log/system.log&lt;/code&gt;.  To use '''Syslog''' notifications, just set &quot;&lt;code&gt;NotifyPlugin: Syslog&lt;/code&gt;&quot; in your &lt;code&gt;fi
nk.conf&lt;/code&gt;.

== Writing Notification Plugins ==

You need to make a perl module that &lt;code&gt;@ISA(Fink::Notify)&lt;/code&gt;.  For more information, run &quot;&lt;code&gt;perldoc Fink::Notify&lt;/code&gt;&quot;.

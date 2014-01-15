A short list of changes MentionMe makes and the methods that it uses.

##Changes
* There is one setting added to the MyAlerts settingsgroup (if available) which allows global on/off for the mention alerts.
* One setting group and five settings created.
* One global template, `mentionme_popup` is created
* One task `mentionme_namecache.php` is created, ran and activated at install
* One cache entry is used during the life of the installation and is cleaned and removed upon uninstall

##Hooks
MentionMe never adds a hook unecessarily. Each listed hook is only added if the current script uses the hook and any mitigating factors (settings/conditions) validate:
<ul>
    <li>parse_message</li>
    <li>mycode_add_codebuttons (setting 'mention_add_codebutton')</li>
    <li>showthread_start (setting 'mention_add_postbit_button')</li>
    <li>postbit (setting 'mention_add_postbit_button')</li>
    <li>xmlhttp (setting 'mention_add_postbit_button')</li>
    <li>MyAlerts Integrated Installations
        <ul>
            <li>datahandler_post_update</li>
            <li>newreply_do_newreply_end</li>
            <li>newthread_do_newthread_end</li>
            <li>myalerts_alerts_output_start</li>
            <li>myalerts_load_lang</li>
            <li>misc_help_helpdoc_start</li>
        </ul>
    </li>
</ul>

##File List
<ul>
    <li>inc
        <ul>
            <li>languages
                <ul>
                    <li>english
                        <ul>
                            <li>admin
                                <ul>
                                    <li>mention.lang.php</li>
                                </ul>
                            </li>
                            <li>mention.lang.php</li>
                        </ul>
                    </li>
                </ul>
            </li>
            <li>plugins
                <ul>
                    <li>MentionMe
                        <ul>
                            <li>classes
                                <ul>
                                    <li>installer.php</li>
                                </ul>
                            </li>
                            <li>images
                                <ul>
                                    <li>donate.gif</li>
                                    <li>index.html</li>
                                    <li>pixel.gif</li>
                                    <li>settings.gif</li>
                                </ul>
                            </li>
                            <li>mention_alerts.php</li>
                            <li>mention_install.php</li>
                            <li>functions_install.php</li>
                            <li>install_data.php</li>
                            <li>button_images.php</li>
                        </ul>
                    </li>
                    <li>mention.php</li>
                </ul>
            </li>
            <li>tasks
                <ul>
                    <li>mentiome_namecache.php</li>
                </ul>
            </li>
        </ul>
    </li>
    <li>jscripts
        <ul>
            <li>mention_codebutton.js</li>
            <li>mention_thread_multi.js</li>
            <li>mention_thread.js</li>
        </ul>
    </li>
</ul>
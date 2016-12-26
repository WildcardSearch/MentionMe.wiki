A short list of changes MentionMe makes and the methods that it uses.

##Changes
* One setting group and seven settings created.
* Three templates created
* One task `mentionme_namecache.php` created
* One cache entry is used during the life of the installation and is cleaned and removed upon uninstall

##Hooks
MentionMe never adds a hook unnecessarily. Each listed hook is only added if the current script uses the hook and any mitigating factors (settings/conditions) validate:
<ul>
    <li>parse_message</li>
    <li>showthread_start (setting 'mention_add_postbit_button')</li>
    <li>postbit (setting 'mention_add_postbit_button')</li>
    <li>xmlhttp (setting 'mention_add_postbit_button')</li>
    <li>MyAlerts Integrated Installations
        <ul>
            <li>datahandler_post_update</li>
            <li>newreply_do_newreply_end</li>
            <li>newthread_do_newthread_end</li>
            <li>global_start</li>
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
                                    <li>index.html</li>
                                    <li>MentionMeCache.php</li>
                                    <li>MentionMeFormatter.php</li>
                                    <li>WildcardPluginCache.php</li>
                                    <li>WildcardPluginInstaller.php</li>
                                </ul>
                            </li>
                            <li>alerts.php</li>
                            <li>forum.php</li>
                            <li>index.html</li>
                            <li>install.php</li>
                            <li>install_data.php</li>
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
            <li>Caret.js
                <ul>
                    <li>jquery.caret.js</li>
                    <li>jquery.caret.min.js</li>
                </ul>
            </li>
            <li>js_cursor_position
                <ul>
                    <li>cursor_position.js</li>
                    <li>selection_range.js</li>
                    <li>string_splitter.js</li>
                </ul>
            </li>
            <li>MentionMe
                <ul>
                    <li>autocomplete.js</li>
                    <li>autocomplete.min.js</li>
                    <li>autocomplete.sceditor.js</li>
                    <li>autocomplete.sceditor.min.js</li>
                    <li>thread.js</li>
                    <li>thread.min.js</li>
                    <li>thread_multi.js</li>
                    <li>thread_multi.min.js</li>
                </ul>
            </li>
        </ul>
    </li>
</ul>
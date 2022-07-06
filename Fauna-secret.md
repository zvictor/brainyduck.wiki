<article class="doc">
    <div class="sect1">
      <h2 id="how-to-create-a-fauna-secret"><a class="anchor" href="#how-to-create-a-fauna-secret"></a>How to create a Fauna secret</h2>
      <div class="sectionbody">
        <div class="paragraph">
          <p>It only takes a few seconds to get setup. There are three steps:</p>
          <br />
        </div>
        <div class="sect2">
          <div class="olist arabic procedure">
            <ol class="arabic">
              <li>
                <p><strong>Sign in to your FaunaDB account</strong></p>
                <div class="paragraph">
                  <p>Visit <a href="https://dashboard.fauna.com/accounts/register" target="_blank" rel="noopener">https://dashboard.fauna.com/</a> in your web browser, and log in / sign up.</p>
                </div>
              </li>
              <li>
                <p><strong>Create a database for your new project.</strong></p>
                <div class="paragraph">
                  <p>Skip this step if you have performed it previously.</p>
                </div>
                <div class="openblock">
                  <div class="content">
                    <div class="ulist">
                      <ol>
                        <li>
                          <p>Click the <b class="button">New Database</b> button,</p>
                        </li>
                        <li>
                          <p>Enter <code>faugra</code> as the database name, (or any name you might prefer)</p>
                        </li>
                        <li>
                          <p>Click <b class="button">Save</b>.</p>
                        </li>
                      </ol>
                    </div>
                  </div>
                </div>
              </li>
              <li>
                <p><strong>Create an admin key for the <code>faugra</code> database</strong></p>
                <div class="paragraph">
                  <p>Skip this step if you have performed it previously.</p>
                </div>
                <div class="openblock">
                  <div class="content">
                    <div class="ulist">
                      <ol>
                        <li>
                          <p>Click <b class="button">Security</b> in the left navigation bar,</p>
                        </li>
                        <li>
                          <p>Click <b class="button">New Key</b>,</p>
                        </li>
                        <li>
                          <p>Ensure that the <strong>Database</strong> field matches the database name you just created,</p>
                        </li>
                        <li>
                          <p>Ensure that the <strong>Role</strong> field is set to Admin,</p>
                        </li>
                        <li>
                          <p>Enter <code>Faugra Key</code> into the <strong>Key Name</strong> field,</p>
                        </li>
                        <li>
                          <p>Click <b class="button">Save</b>,</p>
                        </li>
                        <li>
                          <p>Copy the displayed secret, and store it somewhere safe. This is your <strong>fauna secret</strong>!</p>
                        </li>
                      </ol>
                    </div>
                  </div>
                </div>
              </li>
            </ol>
          </div>
        </div>
      </div>
    </div>
    <div class="sect1">
      <h2 id="thats-it"><a class="anchor" href="#thats-it"></a>That&#8217;s it!</h2>
      <div class="sectionbody">
        <div class="paragraph">
          <p>You&#8217;re all done setting up a Fauna secret.</p>
        </div>
        <div class="paragraph">
          <p>From now on, you can run faugra using one of the 2 forms:
            <ul>
              <li><code>npx faugra --secret <strong>&lt;YOUR_FAUNA_SECRET&gt;</strong></code></li>
              <li><code>FAUNA_SECRET=<strong>&lt;YOUR_FAUNA_SECRET&gt;</strong> npx faugra</code></li>
            </ul>
          </p>
        </div>
      </div>
    </div>
  </article>
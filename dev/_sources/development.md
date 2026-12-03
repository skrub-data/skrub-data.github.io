# Development

While `skrub` is still in its early stages, we believe in openness and
community development from the start. Join us in building a great package to
facilitate learning on databases.

<!-- File to ..include in a document with a big table of content, to give
it 'style' --> <script>
 window.addEventListener('DOMContentLoaded', function() {
      (function($) {
 //Function to make the index toctree collapsible
 $(function () {
     $('main .toctree-l2')
         .click(function(event){
             if (event.target.tagName.toLowerCase() != "a") {
                 if ($(this).children('ul').length > 0) {
                      $(this).attr('data-content',
                          (!$(this).children('ul').is(':hidden')) ? '\\u25ba' : '\\u25bc');
                     $(this).children('ul').toggle();
                 }
                 return true; //Makes links clickable
             }
         })
         .mousedown(function(event){ return false; }) //Firefox highlighting fix
         .children('ul').hide();
     // Initialize the values
     $('main li.toctree-l2:not(:has(ul))').attr('data-content', '-');
     $('main li.toctree-l2:has(ul)').attr('data-content', '\\u25ba');
     $('main li.toctree-l2:has(ul)').css('cursor', 'pointer');

     $('main .toctree-l2').hover(
         function () {
             if ($(this).children('ul').length > 0) {
                 $(this).css('background-color', '#88888844');
                 $(this).attr('data-content',
                     (!$(this).children('ul').is(':hidden')) ? '\\u25bc' : '\\u25ba');
             }
             else {
                 $(this).css('background-color', '#88888844');
             }
         },
         function () {
             $(this).css('background-color', '#88888800');
             if ($(this).children('ul').length > 0) {
                 $(this).attr('data-content',
                     (!$(this).children('ul').is(':hidden')) ? '\\u25bc' : '\\u25ba');
             }
         }
     );
 });
      })(jQuery);
  });
 </script>

<style type="text/css">
  main li, div.body ul {
      transition-duration: 0.2s;
  }

  main li.toctree-l1 {
      padding: 5px 0 0;
      list-style-type: none;
      font-size: 150%;
      font-weight: normal;
      margin-left: 0;
      margin-bottom: 1.2em;
      font-weight: bold;
      }

  main li.toctree-l1 > a {
      margin-left: 0px;
  }

  main li.toctree-l1 ul {
      padding-inline-start: 0em;
  }

  main li.toctree-l2 {
      padding: 0.25em 0 0.25em 0 ;
      list-style-type: none;
      font-size: 85% ;
      font-weight: normal;
      margin-left: 0;
  }

  main li.toctree-l2 ul {
      padding-left: 30px ;
  }

  main li.toctree-l2:before {
      content: attr(data-content);
      font-size: 1rem;
      color: #777;
      display: inline-block;
      width: 1.5rem;
      margin-left: -1.5rem;
  }

  main li.toctree-l3 {
      font-size: 88% ;
      font-weight: normal;
      margin-left: 0;
  }

  main li.toctree-l4 {
      font-size: 93% ;
      font-weight: normal;
      margin-left: 0;
  }

  main div.topic li.toctree-l1 {
      font-size: 100% ;
      font-weight: bold;
      background-color: transparent;
      margin-bottom: 0;
      margin-left: 1.5em;
      display:inline;
  }

  main div.topic p {
      font-size: 90% ;
      margin: 0.4ex;
  }

  main div.topic p.topic-title {
      display:inline;
      font-size: 100% ;
      margin-bottom: 0;
  }

  min li {
      list-style-type: none;
  }

  main div.toctree-wrapper ul {
      padding-left: 0;
  }

  main li.toctree-l1 {
      padding: 0 0 0.5em 0;
      font-size: 150%;
      font-weight: bold;
  }

  main li.toctree-l2 {
      font-size: 70%;
      font-weight: normal;
      margin-left: 30px;
  }

  main li.toctree-l3 {
      font-size: 85%;
      font-weight: normal;
      margin-left: 30px;
  }

  main li.toctree-l4 {
      margin-left: 30px;
  }

</style>

* [Vision: Where is skrub heading?](vision.md)
  * [Vision Statement](vision.md#vision-statement)
    * [About](vision.md#about)
  * [Roadmap](vision.md#roadmap)
* [Contributing guide](CONTRIBUTING.md)
  * [Have a question?](CONTRIBUTING.md#have-a-question)
  * [Policy about AI usage in contributions](CONTRIBUTING.md#policy-about-ai-usage-in-contributions)
  * [How can I contribute?](CONTRIBUTING.md#how-can-i-contribute)
    * [Reporting bugs](CONTRIBUTING.md#reporting-bugs)
      * [How to submit a bug report?](CONTRIBUTING.md#how-to-submit-a-bug-report)
      * [How to write an example in the gallery?](CONTRIBUTING.md#how-to-write-an-example-in-the-gallery)
    * [Suggesting enhancements](CONTRIBUTING.md#suggesting-enhancements)
      * [How to submit an enhancement proposal?](CONTRIBUTING.md#how-to-submit-an-enhancement-proposal)
        * [If the enhancement proposal is validated](CONTRIBUTING.md#if-the-enhancement-proposal-is-validated)
        * [If the enhancement is refused](CONTRIBUTING.md#if-the-enhancement-is-refused)
    * [Writing your first Pull Request](CONTRIBUTING.md#writing-your-first-pull-request)
      * [Preparing the ground](CONTRIBUTING.md#preparing-the-ground)
      * [Setting up the environment](CONTRIBUTING.md#setting-up-the-environment)
        * [Fork the project](CONTRIBUTING.md#fork-the-project)
        * [Clone your fork](CONTRIBUTING.md#clone-your-fork)
        * [Set up your environment](CONTRIBUTING.md#set-up-your-environment)
        * [Installing pre-commit hooks](CONTRIBUTING.md#installing-pre-commit-hooks)
        * [Run the tests](CONTRIBUTING.md#run-the-tests)
      * [Implementation Guidelines](CONTRIBUTING.md#implementation-guidelines)
  * [Checking the quality of your code contribution](CONTRIBUTING.md#checking-the-quality-of-your-code-contribution)
    * [Testing the code](CONTRIBUTING.md#testing-the-code)
    * [Checking coverage on the local machine](CONTRIBUTING.md#checking-coverage-on-the-local-machine)
    * [Updating doctests](CONTRIBUTING.md#updating-doctests)
    * [Formatting and pre-commit checks](CONTRIBUTING.md#formatting-and-pre-commit-checks)
    * [Ensuring the documentation builds](CONTRIBUTING.md#ensuring-the-documentation-builds)
    * [Editing the API reference documentation](CONTRIBUTING.md#editing-the-api-reference-documentation)
  * [Submitting your code](CONTRIBUTING.md#submitting-your-code)
    * [Updating the changelog](CONTRIBUTING.md#updating-the-changelog)
    * [Continuous Integration (CI)](CONTRIBUTING.md#continuous-integration-ci)
      * [Integration](CONTRIBUTING.md#integration)
* [How to write an example for the gallery](tutorial_example.md)
  * [Location of the examples](tutorial_example.md#location-of-the-examples)
    * [Dealing with typos in the example](tutorial_example.md#dealing-with-typos-in-the-example)
  * [Writing the example](tutorial_example.md#writing-the-example)
  * [Running the example](tutorial_example.md#running-the-example)
  * [Adding cross-references](tutorial_example.md#adding-cross-references)
  * [Generating the new documentation](tutorial_example.md#generating-the-new-documentation)
  * [Linking your work to examples already in the documentation](tutorial_example.md#linking-your-work-to-examples-already-in-the-documentation)
  * [Merging your example](tutorial_example.md#merging-your-example)
* [Release process](RELEASE_PROCESS.md)
  * [Target audience](RELEASE_PROCESS.md#target-audience)
  * [Process](RELEASE_PROCESS.md#process)
  * [Before starting the process](RELEASE_PROCESS.md#before-starting-the-process)
    * [Install and test the wheel](RELEASE_PROCESS.md#install-and-test-the-wheel)
  * [Steps for a minor release](RELEASE_PROCESS.md#steps-for-a-minor-release)
    * [Preparing the release branch](RELEASE_PROCESS.md#preparing-the-release-branch)
    * [Meanwhile, preparing the post-release PR](RELEASE_PROCESS.md#meanwhile-preparing-the-post-release-pr)
    * [The doc update has succeeded](RELEASE_PROCESS.md#the-doc-update-has-succeeded)
    * [Pushing the wheel to PyPI](RELEASE_PROCESS.md#pushing-the-wheel-to-pypi)
    * [Updating the website repository](RELEASE_PROCESS.md#updating-the-website-repository)
    * [Update the conda-forge recipe](RELEASE_PROCESS.md#update-the-conda-forge-recipe)
    * [Announcing the release](RELEASE_PROCESS.md#announcing-the-release)
  * [Steps for a bugfix release](RELEASE_PROCESS.md#steps-for-a-bugfix-release)
    * [Preparing the release branch](RELEASE_PROCESS.md#id1)
    * [Pushing the wheel to PyPI](RELEASE_PROCESS.md#id2)
    * [Update the conda-forge recipe](RELEASE_PROCESS.md#id3)
    * [Announcing the release](RELEASE_PROCESS.md#id4)

const menu=document.querySelector('.menu-btn');
const nav=document.querySelector('.nav');
if(menu&&nav){menu.addEventListener('click',()=>nav.classList.toggle('open'));}

document.querySelectorAll('form[data-email-form]').forEach(form=>{
  form.addEventListener('submit',event=>{
    event.preventDefault();
    if(!form.reportValidity()) return;
    const data=new FormData(form);
    const type=form.dataset.formType;
    let subject='Website inquiry';
    let lines=[];

    if(type==='employer'){
      subject=`Talent request: ${data.get('role')||'New hiring need'}`;
      lines=[
        'EMPLOYER TALENT REQUEST','',
        `Company: ${data.get('company')||''}`,
        `Contact: ${data.get('contact_name')||''}`,
        `Email: ${data.get('email')||''}`,
        `Phone: ${data.get('phone')||''}`,
        `Role to fill: ${data.get('role')||''}`,'',
        'Hiring details:',data.get('details')||''
      ];
    }else if(type==='candidate'){
      const fullName=`${data.get('first_name')||''} ${data.get('last_name')||''}`.trim();
      subject=`Candidate registration: ${fullName||'New candidate'}`;
      lines=[
        'CANDIDATE REGISTRATION','',
        `Name: ${fullName}`,
        `Email: ${data.get('email')||''}`,
        `Phone: ${data.get('phone')||''}`,
        `Area of expertise: ${data.get('expertise')||''}`,
        `Preferred location: ${data.get('location')||''}`,'',
        'Career goals or notes:',data.get('notes')||'','',
        'PLEASE ATTACH YOUR RÉSUMÉ TO THIS EMAIL BEFORE SENDING.'
      ];
    }else{
      subject=`Website inquiry: ${data.get('topic')||'General inquiry'}`;
      lines=[
        'WEBSITE CONTACT','',
        `Name: ${data.get('name')||''}`,
        `Email: ${data.get('email')||''}`,
        `Topic: ${data.get('topic')||''}`,'',
        'Message:',data.get('message')||''
      ];
    }

    const success=form.querySelector('.success');
    if(success){success.style.display='block';success.scrollIntoView({behavior:'smooth',block:'nearest'});}
    const href=`mailto:chad@oliverhudsonrecruitment.ca?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(lines.join('\n'))}`;
    window.location.href=href;
  });
});

document.querySelectorAll('[data-year]').forEach(el=>el.textContent=new Date().getFullYear());
